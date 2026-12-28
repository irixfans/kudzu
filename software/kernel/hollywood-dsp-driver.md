# SGI Hollywood DSP audio driver and its user interface

The IRIX driver for the Indigo's audio, the "Iris Audio Processor": a Motorola DSP56001 behind the HPC1. People ask for it as `hdsp`
(the driver and `/dev/hdsp`), Hollywood DSP, `kdsp` (the framework that replaced it), `indigo_dd` (the 6.5 Indigo driver) or
`dsploader`/`hdsp.lod` (the microcode). Not the Sonic Solutions HDSP PCI audio card, which is a different product.

This page covers the character device, its requests, its ring buffers and what the driver does to the hardware. The hardware
(registers, SRAM, DMA, the microcode and the ring protocol it speaks) is in the chips repository: `platforms/ip20/audio.md`,
`audio-rings.md`, `audio-microcode.md`, `audio-dsp56001.md`, `devices/hal1` and `devices/hpc1`. Labels as in
[AGENTS.md](../../AGENTS.md): **established**, **inferred** or **unknown**.

## Drivers and binaries

| Release | Driver | Read here |
|---|---|---|
| IRIX 5.3, IP12 and IP20 | `hdsp.o`, a standalone character driver | the IP12 build, `IP12boot/hdsp.o` (ECOFF, 18356 bytes, sha256 `5c8067e4...fdd4`). The IP20 build (17992 bytes, `37ccd66a...84da`) was not re-read here; chips `platforms/ip20/audio.md` reads it and reports the same register set and request table size. |
| IRIX 6.5, IP20 | `indigo_dd.o` over the `kdsp` framework | read in chips `platforms/ip20/audio.md`; same DSP registers and ring protocol |
| IRIX 6.5, all platforms | `kdsp.a` (`kdsp_di.o`, `kdsp_events.o`, `audutil.o`), device independent | 6.5.22 IP22, IP27, IP30, IP32, IP35 and 6.5.30 IP27, IP30, IP32, IP35 |

The `master.d` entries give both `hdsp` and `kdsp` character major 53, and `kdsp` says "use instead of hdsp", so only one can be
configured. `indigo_dd` (prefix `indigo_`) depends on `kdsp`. The 6.5.22 and 6.5.30 IP27, IP30 and IP35 trees carry the `hdsp`
configuration entry but no `hdsp` object. **Established**.

Offsets for `hdsp.o` below are `.text` offsets in the IP12 build. Offsets for `kdsp` are in the 6.5.22 IP22 `kdsp_di.o` (N32, not
stripped), usually relative to the start of `kdspioctl` (`.text` `0x2224`, `0x160c` bytes); a figure after another function's name is
that function's offset in the object's `.text`.

The other platforms' builds dispatch the same 38 request numbers through their jump tables as IP22 (**established**, the 244-entry
table read in each build). The differences found are in the [old-style parameter table](#old-style-parameter-table). The 64-bit
kernels also copy 16 bytes rather than 8 for the two requests that carry a pointer (14 and 16).

The public driver header is shared by `hdsp` and `kdsp`; request numbers 0 to 7 and 14 to 17 name the same operations in both (**established**); the tables below give the differences.

## Device nodes and minors

`/dev/MAKEDEV hdsp` (6.5.7 script) makes the nodes when `hinv` reports audio or a DIVO board: `hdsp0master` (minor 0), `hdsp0control`
(minor 1), `hdsp0r2` to `hdsp0r17` (minors 2 to 17) and `hdsp0events` (minor 256). `kdspopen` (`0x1b08`), `kdspmap` (`0x1dfc`) and the
top of `kdspioctl` use the same split. **Established**.

| Minor | Role | Notes |
|---|---|---|
| 0 | master | Gets the slot-allocation request. |
| 1 | control | The only minor that may issue reset and activate. Mode 0600. |
| 2 to 17 | client ports | A 16-entry state table: -2 unopened, -1 opened but not mapped, 0 mapped. An open of a taken port, or with no free ring record, returns EBUSY (16). |
| 256 | event queues | A clone node: every open takes one of 64 queues and returns a new device with minor 257 plus the queue index (`eventq_open`, `kdsp_events.o` `0x2c0`); ENODEV (19) when all are taken. Event requests use `minor - 257`. |

A client asks the master for a free minor (request 2), opens that node, maps it, then acquires its ring.

`hdsp` 5.3 has 12 client slots, minors 2 to 13, and 30 ring records shared with its two kernel rings. It has no event queues and
`hdspopen` (`0x1c0`) does not bound the minor. `hdspopen` returns ENODEV when the PROM reported no audio node.

## Registers the driver touches

The HPC1 DSP registers, by KSEG1 address `0xbfb80000` plus offset; widths and side effects are in chips `devices/hpc1`.
**Established** from `hdsp.o` (table at `.data`, `hdspinit` `0x0`, `hdspioctl` `0x5e8`, `hdspintr` `0x18f4`).

| Offset | Use |
|---|---|
| `+0x1b0` | 9 holds the DSP in reset with 32K SRAM, 8 runs it |
| `+0x1a0` | interrupt status: bit 0 end of DMA, bit 1 DSP wrote the transmit word, bit 2 DSP read the receive word. `hdspinit` stores 0. |
| `+0x1a4` | interrupt enables: stored 0, then 6 (the two handshake sources) |
| `+0x198` | the DSP's handshake word, read once per bit-1 interrupt |
| SRAM `0xbfbe0000` | 32K words of 24 bits in 32-bit slots; the driver uses the words listed under [Bring-up](#bring-up) and [requests](#hdsp-requests-53) |

The driver never programs the DMA registers (`+0x180` to `+0x194`), `+0x19c` or `+0x1b4`; the microcode does the DMA.

Reset values of these registers are **unknown**; no driver reads one before writing it. A hardware reading before the PROM's first
write would settle them. The driver's own defaults are under [Bring-up](#bring-up).

## Bring-up

**Established** for 5.3 (`hdsp.o`, and `dsploader` as read in chips `platforms/ip20/audio.md`); 6.5 `indigo_dd` does the same (chips).

1. The PROM's audio probe leaves `dsp_rev_level` in the kernel, or -1 for no audio.
2. `hdspinit` stores 9 to `+0x1b0` and 0 to `+0x1a0` and `+0x1a4`. With an audio node it adds the inventory entry (type 0,
   "Iris Audio Processor"); without one it runs a two-word SRAM test that always ends with the driver marked absent. It then sets up
   the ring records, hooks local interrupt source 12 with `setlclvector` and stores 6 to `+0x1a4`.
3. `rc2` runs `dsploader -a hdsp.lod` in the foreground (`etc/init.d/audio`, linked as `etc/rc2.d/S83audio`). It opens
   `/dev/hdsp/hdsp0control`, maps `0x20000` bytes of SRAM at `0xbfbe0000` through `/dev/mmem`, issues request 0, stores the
   6,418-word `/usr/etc/audio/hdsp.lod` with plain writes, and issues request 1. The `.lod` is identical in 5.3 and 6.5.
4. Request 0 stores 9. Request 1 stores 9 and waits 50 microseconds, creates a 301-word command ring and a 21-word reply ring (first
   time only), writes SRAM words 0 to 2 (command ring physical address low 16 bits, high 16 bits, size) and 3 to 5 (the same for the
   reply ring), 0 to word 24, `0x7fffff` to words 48 and 49, stores 8, and sleeps until the DSP interrupts with a handshake word of 30
   or more.

Request 1 also resets the driver's parameters: input source 1 (microphone), both sets of input attenuation `0x30`, input and output
rate codes 0, output gains `0x80`, speaker mute 0, ring counts 0. They are not sent to the DSP then.

## mmap region

One region per client port, the ring. There is no register or SRAM window in either driver; `dsploader` reaches SRAM through
`/dev/mmem`. **Established**.

- `kdspmap` (`0x1dfc`): minors 0 and 1 get EBADF (9). Length above 0 and at most `0x190000` (the public header's maximum ring length),
  else EINVAL. Pages are allocated by the kernel (cache-colour aligned where needed) and mapped with `v_mapphys`; the first 16 bytes
  are the ring header, data from `+16`, and the header is cleared after mapping. ENOMEM (12) if allocation fails.
- `hdspmap` (`0x258`): length 4096 to `0x100000` bytes, else EFBIG (27); EBUSY with no free record. The header is cleared at acquire.
- Unmap destroys an acquired ring (`hdsp` sends the DSP the free command and waits for its reply); close only frees the port.

## Ring buffer (host side)

- Header, four 32-bit words at the start of the mapping: head, tail, interrupt request, fill point (the shipped header's names).
  Indices count 32-bit data locations; a DSP sample is the low 24 bits.
- The host writes the tail of a ring it fills and the head of a ring it drains; the DSP writes the other by DMA. A host about to sleep
  stores 1 to the request word; the interrupt routine or poll sets and clears it. The DSP interrupts when the request word is set and
  the pending measure (queued words for a ring the host fills, free words for one the DSP fills) is below the fill point.
  **Established**; the DSP side and the command words are in chips `platforms/ip20/audio-rings.md`.
- Acquire (`acquire_rb`, `0x7b10`; `hdsp` request 3): direction byte 0 is a ring the DSP fills (input to the CPU), 1 a ring the host
  fills. `kdsp` sets the ring's resource type to `0x20000018` (output port) for 0 and `0x20000017` (input port) for 1, so the type is
  named from the system's side. Any other value is EFAULT.
- `kdsp` stores usable locations as `nlocs - 4`, `nbytes = nlocs * 4`, and requires `nlocs * 4` within the mapped length (EFAULT).
  `hdsp` makes the same length check and tells the DSP the size is `nlocs - 4`, but keeps `nlocs` for its own poll arithmetic.
- Folding and sign extension are flag bits in the public header (to-CPU 0, from-CPU 1, folded 2, sign-extend 4). The private ring
  flags (user-mapped 8, split header 0x10, no-defer 0x20, master 0x40, direct 0x80, dormant 0x100, subcode 0x400, big samples 0x800)
  live in one word of the port record (`+0x1a4`) in `kdsp`. No held host path selects the folded DMA mode.
- Two per-port words hold the frame size in locations: `+0x1ac` is the channel count, six times that for big-sample formats;
  `+0x160` is the slack the timer callback subtracts from the space (`0x254`) and is the same value, except that setting channels
  on a user-mapped ring whose client has not declared version 5 makes it 1 (6 for big samples) (`kdsp_set_channels`, `0x3980`).
- Ring errors: request 6 reports a 48-bit sample position as two 24-bit halves, low first (`kdspioctl` case 6, `0x1188`).
- Flush (request 12, `0xf78`) shifts the frame count by the port's frame shift, clamps it to the amount queued (`word1 - word0`,
  wrapped) and pulls the second index (tail) back toward the first by that amount; returns the frames removed. The second index is the
  host's write position on a ring the host fills, so this discards unplayed data (**inferred** for the intent).

## hdsp requests (5.3)

`hdspioctl` (`0x5e8`) takes a request number below 18 from a jump table (`.rdata` `0x10002304`) and serialises callers on a busy
flag. Requests 8 to 13 and everything above 17 return EINVAL (22): no flush, position, resource, connection, parameter-info or event
requests, and no direct rings. **Established**. "Client" means minor 2 or above, else EACCES (13).

| # | Name | Argument | Effect |
|---|---|---|---|
| 0 | reset | none | Control minor. Stores 9 to `+0x1b0`. |
| 1 | activate | none | Control minor. See [Bring-up](#bring-up). ENOMEM if a ring cannot be allocated. |
| 2 | find free minor | out int | The first free minor (2 to 13), or -1. |
| 3 | acquire ring | in `{int nlocs; char direction}` | Client. ENXIO (6) before activate, EEXIST (17) unless mapped, EFAULT for a bad size or direction. Sends command 4 and waits; a nonzero reply status gives EBUSY. |
| 4 | set parameters | in `[n, (param, value)...]`, n to 64 | Stores each value, sends command 7 and returns the reply's status word as the call's result. Out-of-range pairs are dropped silently. Sends nothing before activate. |
| 5 | get parameters | same, values filled in | Returns the driver's copies; 12 to 14 are read from SRAM words 24, 48 and 49; 9 is 4 minus the two ring counts; 17 is 1. |
| 6 | get ring status | out 5 ints | SRAM words 26, 30 and 36 plus the DSP ring id (flags, type, length), then the 48-bit position, read through a DSP address held in word 38 plus the id (low half there, high half `0x4000` words above). Reads only. |
| 7 | set ring status | in 5 ints | Writes the first int to SRAM word 26 plus the DSP ring id and ignores the rest. |
| 14 | list parameters | in `{int *buf; int count}` | Copies up to `count` ints of (param, kind) pairs; returns 30. |
| 15 | parameter limits | param in, `{min, max}` out | ENOENT (2) if absent. |
| 16 | parameter name | in `{int param; char *buf}` | ENOENT if absent. |
| 17 | parameter default | param by value | The call's result. |

Set (request 4) accepts: 0 below 3; 1, 2, 5, 6, 18, 19 below 256; 3 and 4 below 128 (the rate codes of the header, not Hz); 12 and 16
below 2; 13 and 14 below `0x800000`. Setting one output gain sends both and clears mute; mute sends both gains as 0. 18 and 19 are
stored but not sent. 0 to 6 and 12 to 14 go to the DSP, and 12 to 14 are also written to SRAM.

`hdsppoll` (`0x490`) reports a ring ready when the pending measure above is below the fill point, else stores 1 to the request word.
`hdspintr` (`0x18f4`) handles one status bit per call. For bit 1 it stores `0xfffffffd` to `+0x1a0` and reads `+0x198`: below 30 is a
DSP ring id, whose ring handler wakes the sleeper (kernel ring) or calls `pollwakeup` (user ring), clearing the request word; 30 or
more wakes the activate sleep. Bits 2 and 0 are cleared by read-modify-write and ignored.

## kdsp requests (6.5)

Dispatch: `kdspioctl` (frame `0xf10`) reads the minor, loads the port's state byte (or -3 for minors 0, 1 and 256 up), and jumps
through a table of 244 entries (`.rodata` `+0xa38`; a request of 244 or more returns EINVAL). All requests not in the table below fall
to EINVAL: the table has 38 live entries. "Mapped" means the port's state byte is 0; a request that needs it returns EACCES (13)
otherwise. Errors are the `errno.h` values. **Established** unless a row says otherwise.

| # | Name | Argument at the user pointer | What it does (target in `kdspioctl`) |
|---|---|---|---|
| 0 | reset | none | Minor 1 only (else EACCES). Calls an optional per-subsystem hook at `+0x11c` of the subsystem table, without taking the framework lock (0xabc, hook call at 0xc98). **hdsp:** the hardware reset (clear microcode). |
| 1 | activate | none | Minor 1 only. Takes the framework lock and calls the hook at `+0x120` (0xaa8, 0x1088). In the Indigo's `indigo_dd` these two slots are `dsp_reset` and `dsp_activate`; see [Bring-up](#bring-up). |
| 2 | find free minor | out: one int | Scans the 16 client state bytes for -2; stores `index + 2` (so 2 to 17) as the result; none free stores -1 (0xa2c, 0xeb0). |
| 3 | acquire audio ring | in: 8 bytes `{int nlocs; char direction}` | Requires a client minor that is mapped (state byte 0; else EEXIST 17 when mapped state is wrong); calls `acquire_rb` (0x9d4). The return value is 0 or the helper's error. |
| 4 | set old-style parameters | in: array of ints, `[n, (param, value) x ((n-1)/2)]`, n up to 64 | `copyin` the length then the whole array; calls `kdsp_old_set_params` under the lock (0x934, set branch 0x122c). |
| 5 | get old-style parameters | in/out: same array | Fills the values; `copyout` n ints (0x934, 0x9a0). |
| 6 | get ring status | out: 5 ints | Error count, last error type, error length (in frames), then the 48-bit error position as two 24-bit ints (0x1188). Mapped only. |
| 7 | set ring status | in: 5 ints | Mapped only. Copies the 20 bytes in and does nothing with them (0x1068). **Established** (whole path read). |
| 8 | set ring info | in: 24 bytes `{char name[20]; int alversion}` | Mapped only. Copies at most 31 name bytes into the port record at `+0xa0` (NUL at `+0xbf`), stores the version at `+0x1dc`; sets the ring's slack word (`+0x160`) from its locations-per-frame word (`+0x1ac`), six times that when the version is 5 or more and the big-sample flag is set (0xfec; see [Ring buffer](#ring-buffer-host-side)). |
| 9 | get all ring info | out: array of 56-byte records | Walks the allocated-ring list and fills one record per port: name (19 bytes plus NUL), owner pid (+0x14), type, error count, channels, head, tail, position count; copyout `count * 56` bytes; the return value is the count (0x800). No state check. |
| 10 | set ring channels | by value: channel count | Opened but not yet mapped only (state -1; else EACCES). Calls `kdsp_set_channels(port, n)`; zero from it gives ENXIO (6) (0x7ec, 0xfd4). |
| 11 | get ring position and time | out: 24 bytes `{u64 sample count; u32 head; u32 tail; u64 system time}` | Mapped only. Under the framework's raised priority, starts from the hardware record's 64-bit sample counter, adds or subtracts the queued frames depending on direction, and copies out head and tail. The last 8 bytes (system time) are not written by this path (0x7dc, 0x10f0). |
| 12 | flush | by value: frame count | Mapped only; see above (0x7cc, 0xf78). |
| 13 | port control | rejected, EINVAL | In the public header; **kdsp has no entry (0xbc)**; `hdsp` rejects it too. |
| 14 | list old-style parameters | in/out: `{int *buf; int count}` | Copies up to `count` entries of the old-parameter table (pairs of param, kind) and returns twice the table's entry count (0x708): 34 on IP22, 32 where the table has 16 entries (**inferred** for those). |
| 15 | old parameter limits | in: int parameter; out: two ints in place, min then max | Looks the parameter up in the old-style table (0x6a8). ENOENT (2) if absent. |
| 16 | old parameter name | in: `{int param; char *buf}` | Copies the name string and NUL; ENOENT if absent (0x644). |
| 17 | old parameter default | in: `{int param}` | Returns the initial value as the call's result (0x608). |
| 18 | acquire direct audio ring | rejected, EINVAL | **kdsp has no table entry**, yet the acquire path tests for number 18 and passes a direct-ring flag (0x80): the code is shared, the table entry was left out. `hdsp` rejects it too. |
| 19 | get ring system-time and sample count | out: 24 bytes | Mapped only. Calls the hardware record's position-and-time hook at `+0x158`, or computes the sample count and converts a tick count with `ust_to_nano` when the hook is absent (0xf20, 0x14d0). |
| 20 | get resource | out: one int | Returns the caller's resource id for this ring (the field at `+0x98`) (0x5e8, 0xefc). |
| 21 | set device | by value: resource id | Mapped only. Stores the id in the port record (`+0x1e4`), where `acquire_rb` later connects the ring to it (0x5d8, 0xed0). No validation here. |
| 22 | connect | in: count then `count * 24` bytes of 24-byte parameter/value triplets, count up to 64 | Walks the list; recognised parameters are the source (0x10000016), destination (0x10000017), association (0x10000027) and sample format (0x1000002d) tokens; finds or creates a connection; returns the connection id (0x4b0). Source and destination tokens are checked for resource subtype and ownership, with the capability bit 37 as the override (`cap_able`); refusal is EPERM (1), an unknown resource ENODEV (19), a bad count EFAULT (14). |
| 23 | disconnect | by value: connection id | Checks the resource is a connection and that the caller owns it or holds capability bit 37, then deletes it (0x48c, 0xd3c). EPERM (1) if refused, ENODEV (19) if unknown. |
| 24 | set parameters | in/out: count then `count * 24` bytes, count up to 64 (outside 0 to 64 is EFAULT, 14) | Applies the list through `kdsp_pv_list_op` (set operation); copies back the results; returns the number applied (0x3dc). |
| 25 | get parameters | same | Same call, get operation (0x3dc). |
| 26 | query value set | in/out: 56 bytes (see below) | Looks up the resource and parameter, fills the caller's set buffer with up to `setsize` 8-byte values, returns the element count (0x348). |
| 27 | parameter info | in/out: 168 bytes (see below) | Returns the type, element type, maximum element counts, name and initial/min/max values for one parameter of one resource (0x314, 0xd60). |
| 28 | resource by name | in/out: 116 bytes `{char name[80]; int ids[8]; int count}` | Resolves a name path to up to 8 resource ids and the depth (0x268). |
| 29 | set ring format | by value: format token | Opened but not yet mapped only (else EACCES). Looks the token up in an 8-entry table (first the 32-bit audio sample, then the seven tokens below); ENXIO (6) if absent. Stores the table index in the port record (`+0x1a8`), sets the subcode flag for any nonzero index and clears it for index 0, and sets the big-sample flag when the entry's fourth word is 2 or more (0x254, 0xcbc). |
| 101 | event get | out: 64-byte event | Removes one event from queue `minor - 257` (0x220). Negative result from the queue is returned as the error. |
| 104 | event check | in/out: 64 bytes | Looks for a matching event (0x1d8). |
| 110 | event queue allocate | none | Allocates the queue for this minor (0x1c8). |
| 112 | event source mask set | in: 24 bytes `{int src; int pad; i64 mask; void *event}` | (0x1a8, 0xb0c). |
| 113 | event source mask clear | in: same | (0x18c, 0xafc). |
| 116 | event queue flush | none | (0x17c). |
| 118 | event pending count | out: one int | (0x148). |
| 241 to 243 | internal | none, out 68 bytes for 242 | Timing statistics of the framework's timer callback: 241 switches collection off, 243 zeroes the block and switches it on, 242 copies out its 68 bytes (see below). **Established**. |

The public header also defines event requests 102 (put), 103 (peek), 111 (queue dump) and 117 (queue info), and requests 13 and 18:
`kdsp` rejects all of them, and so does `hdsp`.

The statistics block of request 242 (`kdsp_update_timing_stats`, `0x9384`): word at `+8` the longest interval between timer
callbacks, `+0xc` the sum of intervals, `+0x10` their count (sum and count restart when the sum wraps), `+0x1c` how many intervals
exceeded `ust_freq / 500`, `+0x20` `ust_freq`. The other words are not written by this code.

## Structures (sizes confirmed by the copy lengths above)

Layouts from the public header, field names mine. Offsets and sizes are for the N32 ABI; 64-bit pointers pad the same way.

- **Parameter/value triplet (24 bytes).** `+0` int parameter token; `+4` int reserved; `+8` 8-byte value (a union of int, pointer and 64-bit);
  `+16` short input length; `+18` short second-dimension input length; `+20` short output length; `+22` short second-dimension output length.
  Confirmed: the dispatcher copies `n * 24` bytes.
- **Ring status (20 bytes).** Error count, error type, error length, two position halves. Confirmed by cases 6 and 7.
- **Ring position and time (24 bytes).** 8-byte sample count, int head, int tail, 8-byte system time. Confirmed by the 24-byte copyout in cases 11 and 19.
- **Set ring info (24 bytes).** 20-byte name, int version. Confirmed (0x18 copy).
- **Get ring info (56 bytes).** 20-byte name, pid, type, ring id, version, error count, channels, head, tail, locations. Confirmed (0x38 stride in case 9).
- **Acquire request (8 bytes).** Int `nlocs`, byte direction, 3 bytes padding. Confirmed (8-byte copy; byte at `+4` read by `lbu`).
- **Event (64 bytes).** Int source, int resource, int parameter, 4 bytes padding, 8-byte time stamp, 8-byte value, 32-byte buffer. Confirmed
  (0x40 copies).
- **Event source mask (24 bytes).** Int source, 4 bytes padding, 8-byte mask, pointer (padded to 8). Confirmed (0x18 copy).
- **Value-set query (56 bytes).** 8-byte set buffer pointer, int version, int resource, int parameter, int maximum size, 8 spare ints.
  Confirmed (0x38 copy; resource at `+0xc`, parameter at `+0x10`, size at `+0x14`).
- **Parameter info (168 bytes).** Int resource, int parameter, int value type, int element type, int max elements, int second max, 32-byte
  name (at `+0x18`), five 8-byte values (initial, min, max, min delta, max delta), special-values word, operations word, 60 spare bytes.
  Confirmed (0xa8 copy; name at `+0x18`; the value-type and element-type words read from short fields of the internal record).
- **Resource-by-name (116 bytes).** 80-byte name, 8 ints, a count. Confirmed (0x74 copy; ids from `+0x50`, count at `+0x70`).

## Old-style parameter table

Each entry: parameter number, kind (1 enumerated, 2 range, -2 count, -1 digital rate), minimum, maximum, initial value, name.
**Established** (tables read: `hdsp.o` `.data` at `0x1000245c`, `kdsp_di.o` `.data` `+0x4c0` on IP22 and IP32, `+0x800` on IP30,
`+0x738` on IP27 and IP35).

Parameters: 0 input source (0 to 2, "Line/MIC/AES"), 1 and 2 left and right input attenuation (0 to 255), 3 and 4 input and output rate
(initial and maximum 48000), 5 and 6 left and right output gain (0 to 255), 7, 8 and 9 input, output and unused ring counts, 12 monitor
control (0 to 1), 16 speaker mute (0 to 1), 17 microphone mode. Entries that differ:

| Driver | Entries | Ring count maximum | 13, 14 monitor attenuation | 15 system channel mode | 17 mic mode | 18, 19 second input attenuation | 20 digital input rate (32000 to 48000) |
|---|---|---|---|---|---|---|---|
| `hdsp` 5.3 | 15 | 4 | yes | no | 1 only | no | no |
| `kdsp` IP22 | 17 | 16 | no | 2 to 4, default 2 | 1 to 2 | yes | yes |
| `kdsp` IP27, IP30, IP32, IP35 | 16 | 16 | no | no | 1 only | yes | yes |

The order of the table is not the numeric order of the parameters.

A second 8-entry table (`.data` `+0x2d0` on IP22, 32-byte entries) holds the sample formats of request 29: format 0 (32-bit audio) and
tokens `0x1000002f` to `0x10000035`, the public header's channel-status, user and validity parameters 47 to 53. The fourth word is
6 for the first three tokens and 1 for the rest, and request 29 sets the big-sample flag when it is 2 or more. **Established**.
The other words are **unknown**; reading `kdsp_connect` (`0x8290`), which takes the table index, would settle them.

## Interrupts

- `hdsp` and `indigo_dd` hook local interrupt source 12, the DSP line on INT2. Their routines are described under
  [hdsp requests](#hdsp-requests-53); the 6.5 routine acknowledges by read-modify-write of bit 1 where 5.3 stores all ones but bit 1.
  In 5.3 the interrupt wakes sample rings too; in 6.5 it wakes only the two command rings, and sample rings are woken by the timer
  callback. **Established**.
- `kdsp` has no hardware interrupt handler: its init creates `kdsp_timercallback` (`kdsp_di.o` `0x0`), which walks every port and, for
  a ring whose request word is set and whose pending measure is below the fill point, clears the word and flags the port for
  `pollwakeup` through `wake_rbs` (`0xd14`). Back ends move ring state from their own interrupts.

## Errors and timing

- Activate and every command that waits for a reply (acquire, set parameters, ring destroy) sleep with no timeout at a priority
  signals do not break. A DSP that never answers hangs `dsploader`, and with it the boot at `S83audio`. **Established**.
- With no PROM audio node, opens fail with ENODEV, `dsploader` prints that it cannot open the control node, and the boot continues.
- Ring errors reach the program only through request 6.

## Software that uses it

- `libaudio.so.1` (all three ABIs) names three nodes, `/dev/hdsp/hdsp0master`, `/dev/hdsp/hdsp0events` and `/dev/hdsp/hdsp0r%d` (the
  64-bit build lacks the last). It imports `open`, `close`, `ioctl`, `mmap`, `munmap` and `select` but no `read` or `write`, so sample
  data moves through the mapping. `alOpenPort` (n32 address `0xd008dc0`) loads the master name from `_ALhdsp0master` (`0xd01d140`).
  It does not choose between `hdsp` and `kdsp`: whichever owns major 53 answers. It loads no microcode; `dsploader` does.
  **Established** for the strings and imports.
- `audiostate` has no `hdsp` string and reaches audio through the library. The IP22 NG1 `Xsgi` carries the same three node strings
  (statically linked library code, **inferred**). A string search of the held 6.5.30 and 6.5.22 `usr`, `sbin`, `lib`, `lib32` and
  `lib64` finds `hdsp` or `kdsp` node names nowhere else. Whether some program builds a node name at run time is **unknown**; tracing
  opens of major 53 in a running guest would settle it.
- `rad_dd`, `mad_dd`, `a3_dd`, `usbaudio_dd`, `emu_dd`, `a2_dd` and `indigo_dd` are `kdsp` back ends (their `master.d` entries depend
  on `kdsp`, `emu_dd`'s not checked). `rad_dd`, `mad_dd`, `a3_dd`, `usbaudio_dd` and `kdsp_di.o` name the public header in their debug
  records. **Established** for those five, **inferred** for the rest.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Registers the driver touches](#registers-the-driver-touches) |
| reset values | Unknown: the HPC1 DSP registers and SRAM before the PROM writes them; would be settled by a hardware reading before the PROM's first write. Driver defaults are in [Bring-up](#bring-up) |
| bring-up sequence | [Bring-up](#bring-up) |
| interrupts | [Interrupts](#interrupts) |
| DMA and descriptor formats | [Ring buffer](#ring-buffer-host-side); the driver programs no DMA, and the DSP's transfers are in chips `platforms/ip20/audio-rings.md` |
| byte order | [Ring buffer](#ring-buffer-host-side): big-endian 32-bit words, DSP data in the low 24 bits |
| error behaviour | [Errors and timing](#errors-and-timing) |
| timing and ordering | [Errors and timing](#errors-and-timing) and [Bring-up](#bring-up) (50 microsecond reset wait) |
| revision differences | [Drivers and binaries](#drivers-and-binaries), [hdsp requests](#hdsp-requests-53) and [Old-style parameter table](#old-style-parameter-table) |
| software expectations | [Software that uses it](#software-that-uses-it) |
| pixel formats and arithmetic | Not applicable: an audio device |
| algorithms | Not applicable: the driver moves ring words and leaves signal processing to the microcode |
| errata and driver workarounds | Unknown: no erratum is held and no driver path read names one; would be settled by the 5.3 audio subsystem's release notes |
| board wiring | [Interrupts](#interrupts); HPC1 wiring is in chips `platforms/ip20/audio.md` |

## Cold read

Last read at 5240d3a3f370 on 2026-12-28: 9 gaps fixed, 2 hardware-only, 3 model approximations listed below.

Read against the QEMU model at `d9d70dba130c` (`rust/hw/misc/sgi-hpc1`, `hw/audio/sgi-hal1.c`). Hardware-only: the reset values above,
and whether the `+0x1a0` status bits are write-zero-to-clear or plain read-write bits (5.3's `0xfffffffd` store implies the former,
**inferred**).

- With the DSP core off the model raises its line from status bit 1 alone and ignores `+0x1a4`.
- With the core off it answers only activation (handshake `0xffff`), so a later acquire, parameter set or ring destroy sleeps forever.
- It implements the status bits as write-zero-to-clear, which rests on the driver's acknowledge only.

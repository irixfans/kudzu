# Cache error handling in the IP35 kernel

What the IRIX 6.5.30 IP35 kernel (`6.5.30/unix.IP35`, a linked 64-bit image with DWARF) does when the processor takes a
Cache Error exception: how the vector gets to the handler, how the handler reads CacheErr, which errors it repairs and
which panic, and what it records. You may know it as `ecc_handler`, the R10000 cache error or parity handler, or by the
panic `Cache Error (...) Eframe = 0x...` and messages such as `too many primary data cache error exceptions`. The
processors are R12000, R14000 and R16000. The handler reads no PRId, so the same code runs on all of them.

Addresses are kernel virtual addresses. "msg +N" is byte N of the string pool at 0xc0000000015294f0, and "info +N" is
byte N of the per-processor cache error record. The hardware side (CacheErr, check bits, when the exception is posted)
is on the chips pages for [secondary-cache errors](https://github.com/jamesbraid/chips/blob/main/devices/r10000_secondary_cache_ecc/README.md)
and [the caches](https://github.com/jamesbraid/chips/blob/main/devices/r10000_cache/README.md).

## Path of a cache error

The processor sets Status.ERL, puts the return address in ErrorEPC and fetches from 0xa0000100. The code there saves
three registers, jumps to `ecc_exception` in the node's own uncached copy of the kernel text, and that calls
`ecc_handler`. A zero answer returns with `eret`. A nonzero answer is a message string and goes to `ecc_panic`. The
recoverable errors are printed later, from the clock tick, by `ecc_log`.

While ERL is set, interrupts are masked, a second Cache Error is ignored and low user addresses are unmapped and
uncached (R10000 manual, [chips CP0 page](https://github.com/jamesbraid/chips/blob/main/devices/r10000_cp0/README.md)).
The kernel relies on that last point: the handler's save area is addressed as absolute 1024 (0x400) and upwards. Each of
the four processor slices of a node gets its own copy because the Bedrock moves a slice's uncached low-memory accesses
by `slice << 15` bytes ([chips, slice low memory](https://github.com/jamesbraid/chips/blob/main/platforms/ip35/slice-low-memory.md)).
The move is inferred there, not stated by any Bedrock source.

## Installing the vector and the save area

- `_ecc_errorvec` (`6.5.30/unix.IP35`, address 0xc00000000006e440, 88 bytes to `_ecc_end`): the code at the vector. It
  stores `k0` at absolute 1224, `k1` at 1232 and `at` at 1024, builds the address of a jump instruction at
  0xc00000000006e490 (`j ecc_exception`), masks it with 0x5fffffff and ORs in the doubleword at
  absolute 4056, or 0x9000000000000000 when that is zero, then `jr`s there. The handler therefore runs uncached. Established.
- `_hook_exceptions` (`6.5.30/unix.IP35`, address 0xc00000000006dcfc): called from `cboot` (0xc00000000006655c) and
  `initmasterpda` (0xc0000000002937c0). Among the other vectors it copies `_ecc_errorvec` to 0xa0000100. Unlike the
  refill and general vectors, that destination has no slice term: the Bedrock's per-slice move gives each processor its
  own copy (inferred). Established for the copy.
- `ecc_init` (`6.5.30/unix.IP35`, address 0xc00000000007bb94, 200 bytes): called from `allowboot` (0xc000000000066098)
  and `cboot` (0xc000000000066630). Allocates 4096 bytes (`kmem_zalloc`, flags 0x900), writes them back and invalidates
  them from the secondary cache, and stores the uncached address of their top less 16 at absolute 4064, the handler's
  stack. It stores the uncached address of this node's replicated kernel text at absolute 4056, the base the vector code
  uses. It clears no part of the save area. When the allocation fails it prints msg +192 ("Unable to allocate ECCF")
  through `cmn_err` with level 0 and returns. Established.

## Cache-error exception

- `ecc_exception` (`6.5.30/unix.IP35`, address 0xc00000000004a810, 432 bytes, no stack frame): the exception body. It
  takes no arguments and leaves by the `eret` at 0xc00000000004a9bc. The first instruction sets `k1` to 1024, the
  register save area. It stores `s0` to `s7` at +120 to +176, `a0` to `a7` at +24 to +80, `gp` at +216, `sp` at +224 and
  `ra` at +240, builds `gp` (0xc000000001643770) and calls `tfi_save` (0xc000000000061980, the temporaries, `v0`, `v1`,
  `s8`, HI and LO). It then saves Status at +248, Cause at +280, BadVAddr at +272 and EPC at +288 and +352. `s0` is the
  area and `s1` the record at area +360. It sets the status byte at info +38 to 1 if it is zero, and saves ErrorEPC at
  info +0, TagHi at +32, TagLo at +28 and CacheErr at +24. The stack is the doubleword at absolute 4064, or 4048 when
  that is zero. `ecc_handler(s0, s1)` runs. On a nonzero answer it loads `sp` from the doubleword at
  0xffffffffffffc448, rebuilds `gp`, clears the two mode bits 3 and 4 of Status and calls
  `ecc_panic(answer, s0, s1)`, which does not return. On zero it restores TagHi, TagLo, the registers and ErrorEPC,
  clears info +38 and does `eret`. It never writes Status.DE or the CacheErr register. Established.

## Classification

- `ecc_handler` (`6.5.30/unix.IP35`, address 0xc00000000007be10, 2016 bytes, 192-byte frame): `a0` is the saved frame
  and `a1` the record. It returns 0 when the error was repaired and a message string when it was not. Established; the
  steps follow.

First, CacheErr (info +24) with bit 29 (EW, a second error arrived before the first was taken) set ends the routine at
once: `cer_to_hex` writes the register as hexadecimal into the string at msg +244, and the answer is msg +240
(`CER=0x... Multiple cache errors in same unit detected`). Nothing is logged, counted or saved.

Otherwise it takes a slot in the trace ring (below), asks `eccf_recoverable_threshold` whether this class is now over its
limit (call that "over"), zeroes the two tag doublewords at info +8 and +16, and dispatches on bits 31:30, the reporting
unit.

| CacheErr bits | Name | Meaning to the handler |
|---|---|---|
| 31:30 | unit | 0 primary instruction, 1 primary data, 2 secondary, 3 system interface |
| 29 | EW | second error pending |
| 28 | EE | data: tag error on an inconsistent block |
| 27, 26 | D way 1, 0 | data array (secondary and interface: data) |
| 25, 24 | TA way 1, 0; interface: bits 25, 24 are SA, SC | tag address array; system address and command bus |
| 23, 22 | TS way 1, 0; interface: bit 23 is SR | tag state array; system response bus |
| 21, 20 | TM way 1, 0 | data cache state-modify array |
| 13:3 | PIdx | primary index |
| 22:6 | SIdx | secondary index |

The cache address used for a repair is 0xa800000000000000 plus bits 13:3 (primary) or bits 22:6 (interface). Way is
address bit 0.

Primary instruction cache (0): adds one to the word at info +40. For each way whose bits (0x5500000 for way 0,
0xaa00000 for way 1) are set it reads the tag into info +8 or +16. It then invalidates both ways with Index Invalidate
(at the index and at the index with bit 0 flipped) and calls `ecc_force_cache_line_invalid` for both ways. When over, it
calls `failsoft_panic_check`; a nonzero result makes the answer msg +840 (`too many primary instruction cache error
exceptions`). Every other case answers 0.

Primary data cache (1): adds one to the word at info +44. With no way bit set the answer is msg +600 (`unrecoverable -
dcache tag on inconsistent block`) if EE is set, else msg +656 (`unrecoverable dcache error, neither way`). Otherwise,
for each way whose bits are set, it reads the tag (TagHi:TagLo, state in bits 7:6, state-modify in bits 63:61) and tests
in order:

- TM set and state dirty exclusive (3): msg +696 (`unrecoverable - dcache tag mod`);
- TA or TS set and state-modify inconsistent (2): msg +728 (`unrecoverable - dcache tag`);
- D set, state dirty exclusive and state-modify inconsistent: msg +760 (`unrecoverable - dcache data`);
- else Index Writeback Invalidate (D) on that way.

A failing test ends the loop. Afterwards EE replaces the answer with msg +600; otherwise being over replaces it with
msg +792 (`too many primary data cache error exceptions`); otherwise the loop's answer stands.

Secondary cache (2): adds one to the word at info +48 and answers msg +560 (`unrecoverable secondary cache error`).
Every uncorrectable secondary error is fatal in this build. (The 6.5.7 source tree's version of this routine has a
recovery path for clean lines; the shipped handler has none.) Correctable errors do not raise the exception; the
kernel's separate `l2_sbe` routines sample them.

System interface (3): adds one to the word at info +52. Any of SA, SC or SR (0x3800000) answers msg +344
(`unrecoverable SIE`). With neither D way bit (26, 27) set, the answer is msg +368 (`unrecoverable SIE, neither way`).
Otherwise, for each way named, it reads the secondary tag into info +8 or +16. State (bits 11:10) 0, invalid, skips the
way. Otherwise it calls `memerror_handle_uce`, and on a nonzero answer writes zeros over the 128-byte line with eight
`clear_sline` calls at 16-byte steps and does Index Writeback Invalidate (S). In this build `memerror_handle_uce` always
returns 1, so the other two branches (msg +400, `unrecoverable SIE - dirty scache`, for a dirty line, and a plain
invalidate plus `ecc_force_cache_line_invalid`) never run. When over, it prints
`Unrecoverable Interface error: Suspect memory address 0x%x At %s Bank %d` through `cmn_err_tag` 2966 and answers
msg +520 (`too many interface error exceptions.`). The address printed is the cache index address, not a physical
address, so the node name always comes from node 0's entry; the bank is bits 32:30 of the physical address rebuilt from
the last tag read. A node with no name prints msg +0 (`a remote partition`).

All four unit values are handled; the arm for any other (msg +304, `unrecoverable - unknown cache error`) cannot run.

Last, for every answer: the two tag words are copied into the trace slot, the byte at 0xffffffffffffc738 (absolute
-14536) is set to 1 so the clock tick prints the entry, and on a nonzero answer with info +38 not already 2 the byte
becomes 2 and the first 45 doublewords of the frame are copied to area +1080. Then `save_cache_error` records CacheErr
and the tags in the hardware configuration record, for every class that reached the dispatch.

## The recoverable limit

- `eccf_recoverable_threshold` (`6.5.30/unix.IP35`, address 0xc00000000007bc5c, 188 bytes, no stack frame): returns 1
  while a class is within its limit and 0 once it is not. `a1` is the record and `a2` CacheErr. The clock is the Bedrock
  real-time counter at 0x9200000001030100 ([800 ns per tick](ip35-rtc-and-cycle-counter.md)). One window start at
  info +704 is shared by all four classes; each class has a halfword counter, at +712, +714, +716 and +718 for units 0
  to 3. When the window start is zero or 60000000 ticks (48 s) or more have passed, it restarts the window, clears only
  this class's counter and returns 1. Otherwise it adds one and returns 0 once the count reaches 101, so the 102nd error
  in a window trips it. Counters of the other classes keep their values across a restart. A CacheErr with any bit above
  31 set returns 1 untested. Established.
- `failsoft_panic_check` (`6.5.30/unix.IP35`, address 0xc00000000024cb8c, 516 bytes): the last chance before the
  instruction-cache limit panics. It returns 1 (panic) unless all of these hold: the saved Status shows user mode; the
  current thread's processor set (halfword at thread +244) is the processor's own set; the word at
  0xffffffffffffc6a8 is zero; the set index is at least 2; set 2 is not named `system` or `boot` and set 3 is not named
  `system`. Then it shuts the set down (`FAILSOFT: cpuset %s shutting down due to panic condition with CPU %d`), queues
  the thread for the failsoft daemon and returns 0. Established.

## Cache operations

The kernel issues every CACHE instruction through one table, so the handler's operation numbers are the instruction's
operation field.

- `cacheOP` (`6.5.30/unix.IP35`, address 0xc000000000050d38, 380 bytes): `a0` points to a record with the address at +0,
  the operation at +8, TagHi at +12, TagLo at +16 and ECC at +20. It loads the three CP0 registers, jumps into a table
  of 32 `cache N,0(a1)` instructions in the caller's address segment, and stores the three registers back. Established.
- The unnamed wrapper at 0xc00000000007b678 builds that record from `a0` (operation) and `a1` (address) and returns
  TagHi:TagLo as one doubleword. The handler uses 0 Index Invalidate (I), 1 Index Writeback Invalidate (D), 3 Index
  Writeback Invalidate (S), 4 Index Load Tag (I), 5 Index Load Tag (D) and 7 Index Load Tag (S). Established.
- `ecc_force_cache_line_invalid` (`6.5.30/unix.IP35`, address 0xc00000000007bd18, 84 bytes): `a0` address, `a1` way,
  `a2` cache (0 instruction, 3 secondary). With TagLo, TagHi and ECC zero it does Index Store Tag (`a2`+8) then Index
  Store Data (`a2`+28) at address OR way. Established.
- `clear_sline` (`6.5.30/unix.IP35`, address 0xc0000000000644d4, 24 bytes): zeroes TagLo, TagHi and ECC and does Index
  Store Data (S) at `a0`. Established.

## Memory errors through the system interface

- `memerror_handle_uce` (`6.5.30/unix.IP35`, address 0xc00000000006b4d8, 160 bytes): `a0` is CacheErr, `a1` the
  secondary tag, `a2` the frame, `a3` the record. The physical address is CacheErr bits 22:6 OR (tag AND
  0xfffffc000) shifted left 4. If the address's node belongs to this partition, `set_dir_state_POISONED` poisons the
  line in the directory. If it belongs to another partition and the interrupted code was in user mode (saved Status
  bits 4:3 equal 2), it overwrites the saved ErrorEPC at info +0 with 0xabadecca; `ecc_exception` does not reload
  ErrorEPC from anywhere else, so the process resumes there and faults (the intent is inferred). It returns 1 on every
  path. Established.

## Records

The save area sits at absolute 1024 in each slice's low memory:

| Offset in area | Contents |
|---|---|
| 0 to 359 | exception frame |
| 360 (info +0) | ErrorEPC (doubleword) |
| info +8, +16 | tag doublewords, way 0 and way 1 |
| info +24, +28, +32 | CacheErr, TagLo, TagHi (words) |
| info +38 | status: 0 idle, 1 in the handler, 2 panicking |
| info +40, +44, +48, +52 | error counts: instruction, data, secondary, interface |
| info +56 | trace ring, 16 entries of 40 bytes: CacheErr +0, tags +8 and +16, ErrorEPC +24, real-time counter +32 |
| info +696, +700 | next slot to write, oldest slot not yet printed |
| info +704 to +718 | limit window start and four counters |
| 1080 | copy of the frame taken at the first fatal error |

A new entry is dropped when the next slot would reach the oldest, so 15 entries can wait. A next-slot value above 16 is
reduced modulo 16 before use; exactly 16 is not, and would store over the two indexes. The routines here assume the area
starts at zero; `ecc_init` does not clear it.

- `save_cache_error` (`6.5.30/unix.IP35`, address 0xc000000000052a08, 416 bytes): finds this processor's component in
  the node board's KLCONFIG records (matching the Bedrock CPU number at 0x9200000001000020) and writes its error record:
  time at +0, CacheErr at +8, the tags at +16 and +24, and a valid byte of 1 at +56. It does nothing when no component
  matches. Established.

## Panic and log output

- `ecc_panic` (`6.5.30/unix.IP35`, address 0xc00000000007c5f0, 124 bytes): calls `machine_error_dump` with the message,
  prints the record through the print routine below with flags 20, and calls `cmn_err` (flags 16) with
  `Cache Error (%s) Eframe = 0x%x`, giving the frame copy at area +1080. Established.
- The unnamed print routine at 0xc00000000007b6d0 takes flags, a reason, CacheErr, ErrorEPC and the two tags. For each
  nonzero tag it prints one `cmn_err_tag` line (2960 instruction, 2961 data, 2962 secondary) with the physical address
  rebuilt from index and tag and `(Tag Valid)` or `(Tag Invalid)`. For an interface error it prints tag 2964
  (`Interface Error. Suspect physical %s on %s`, DIMM and node), then discards the page with `error_page_discard`, and
  on success prints 2965 (`Recovered from memory error by discarding the page`). Established.
- `ecc_log` (`6.5.30/unix.IP35`, address 0xc00000000007c66c, 284 bytes): called by `tick_actions` when the flag byte is
  set. It clears the flag, warns (`Some recoverable cache errors may not have been logged`) if the ring is full, prints
  each waiting entry with reason `recoverable` and flags 276, and advances the oldest index. So a repaired data or
  interface error reaches the console at the next tick, and a memory page named by an interface error is discarded then.
  Established.
- `ecc_printPending` (`6.5.30/unix.IP35`, address 0xc00000000007c788, 384 bytes): a debugger dump with no direct caller
  in the kernel. It takes a print function and, for each processor, reads that slice's record through an explicit node
  address (node offset `(slice << 15) + 0x568`) and prints the counts and waiting entries. Established.
- `cer_to_hex` (`6.5.30/unix.IP35`, address 0xc00000000007bd6c, 164 bytes): writes `a1` as `0x` hexadecimal digits at
  `a0`. Established.

## Differences in 6.5.22

`6.5.22/unix.IP35` has the same exception body, vector code, limit routine, `memerror_handle_uce`, cache operations and
`save_cache_error` (they differ only in relocated addresses). Its `ecc_handler` (0xc00000000007bc5c, 1992 bytes) has no
`failsoft_panic_check` call: over the limit, an instruction-cache error always panics. Established.

## What a model has to provide

A model that never posts a Cache Error never runs any of this, and IRIX needs nothing from it beyond `ecc_init` and the
vector copy, which are plain stores and cache operations. To exercise it a model has to:

- post the exception with ErrorEPC, ERL and the vector at 0xa0000100, ignoring a second one while ERL is set;
- return the written CacheErr, TagLo and TagHi, and let Index Load Tag (I, D, S) return the states above;
- give each slice its own copy of uncached low memory, including plain kuseg addresses while ERL is set;
- keep the real-time counter running.

## Unknown

- Whether the Bedrock moves kuseg-under-ERL accesses per slice, as this code needs. A store and readback test on a real
  node is described on the [slice low memory page](https://github.com/jamesbraid/chips/blob/main/platforms/ip35/slice-low-memory.md).
- What the IP35 PROM leaves in the save area before the first error. `ecc_init` does not clear it. Settled by reading the
  PROM's memory initialisation over node offsets 0x400 to 0x9c8, or by a boot trace watching those stores.
- Which CacheErr bit patterns R14000 and R16000 parts post for a given fault. Settled by their manuals or a capture
  after a known fault ([chips](https://github.com/jamesbraid/chips/blob/main/devices/r14000/README.md)).

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Classification](#classification) and [Records](#records); CacheErr itself is on the chips pages linked above |
| reset values | Unknown: the save area's contents before the first error; would be settled by reading the PROM's memory initialisation |
| bring-up sequence | [Installing the vector and the save area](#installing-the-vector-and-the-save-area) |
| interrupts | [Path of a cache error](#path-of-a-cache-error) |
| DMA and descriptor formats | Not applicable: the handler drives no DMA |
| byte order | [Records](#records); all fields are read and written by the big-endian processor |
| error behaviour | [Classification](#classification) |
| timing and ordering | [The recoverable limit](#the-recoverable-limit) |
| revision differences | [Differences in 6.5.22](#differences-in-6522) |
| software expectations | [Path of a cache error](#path-of-a-cache-error) and the sections after it |
| pixel formats and arithmetic | Not applicable: no pixel data |
| algorithms | [The recoverable limit](#the-recoverable-limit) |
| errata and driver workarounds | Not applicable: the routines test no processor or Bedrock revision |
| board wiring | Not applicable: the exception is internal to the processor and takes no board signal |

Checklist: complete

## Cold read

Last read at 954bee1 on 2026-12-28: 4 gaps fixed, 2 hardware-only, 3 model approximations listed below.

Hardware-only: whether the Bedrock moves kuseg-under-ERL accesses per slice, and which CacheErr patterns R14000 and
R16000 parts post. The PROM's initial contents of the save area are not hardware-only but were not traced. Model and
manual pages read: `target/mips` and `r10000.rst` and `bedrock.rst` on `sgi-origami` at `bd78d032e02e`.

- No access ever posts a Cache Error, and CacheErr reads zero, so none of the handler runs under emulation.
- The model does not move kuseg references per slice while ERL is set, so two slices of a node would share the save area
  at 0x400 if an error were ever injected.
- Index Store Data (S) stores check bits without computing or checking them.

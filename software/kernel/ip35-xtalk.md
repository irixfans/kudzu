# IP35: the crosstalk layer and its Bedrock provider

What the IRIX 6.5.30 IP35 kernel (`6.5.30/unix.IP35`) does with the Bedrock's XIO port and the crossbar behind it.
Also asked for as: Crosstalk, XIO, `xtalk`, `xwidget`, `xswitch`, the hub provider (`hub_piomap_alloc`,
`hub_set_piomode`, `hub_widget_reset` and the other `hub_*` routines), small window, big window, ITTE, PRB, `xbow`.
The part common to all platforms (part table, discovery, hardware-graph paths, interrupt calls) is in
[xtalk-software.md](xtalk-software.md). Register layouts are on the
[Bedrock II page](https://github.com/jamesbraid/chips/blob/main/devices/bedrock_ii/registers.md) and in QEMU's
[Bedrock](https://github.com/jamesbraid/qemu-sgi-origami/blob/sgi-origami/docs/system/mips/sgi/hardware/bedrock.rst)
and [XBridge](https://github.com/jamesbraid/qemu-sgi-origami/blob/sgi-origami/docs/system/mips/sgi/hardware/xbridge.rst)
manual pages.

Everything here is established from the instructions at the addresses given, unless it says otherwise. Register
offsets are Bedrock I/O-interface offsets (`0x400000` upwards); the kernel reaches them at
`0x9200000001800000 + (NASID << 33) + offset`.

## Provider start-up

`hub_provider_startup` (`0xc000000000062d48`) calls the PIO set-up at `0xc0000000000620b4` and then two empty
DMA and interrupt set-ups. The PIO set-up:

- gives each widget 0 to 15 a fixed small-window map of 16 MiB at node I/O offset `widget << 24`. Widget 0 is the
  exception: its map points at offset `0xe0000000`, which is big window 6;
- writes `0x300` (widget 3, which XIO does not have, offset 0) to translation entries 0 to 5 at `0x400160` to
  `0x400188`, marking big windows 0 to 5 free;
- calls `hub_set_piomode` with mode 1.

Translation entry 6 (`0x400190`) is not touched there. `mlreset` writes 0 to it on every node (`0xc00000000004dc8c`):
widget 0, offset 0, memory space. That is how the crossbar's own registers are reached through window 6.

`hub_set_piomode` (`0xc000000000062f70`) saves the outbound widget access register (`0x400110`), writes 0 to it,
sets up the request buffers, and restores it. With widget control (`0x400020`) bit 17 (direct connect) set, widget 0
gets 3 credits; otherwise (a crossbar) it gets 1. Widgets 8 to 15 get 3 each. `io_xswitch_widget_init` calls it again
with mode 2 (`0xc00000000004c14c`, `0xc00000000004c244`).

`hub_setup_prb` (`0xc000000000062edc`) rewrites one request buffer register, `0x400198` for widget 0 and
`0x4001a0` to `0x4001d8` for widgets 8 to 15. It sets bits 47:43 to 1, clears bits 37:24 and 21:8, puts the credit
count in bits 7:0 and sets bit 42 (fire-and-forget) unless the mode is 1. The image ships `force_fire_and_forget` = 1
and `ignore_conveyor_override` = 0, which together turn every mode 1 request into mode 2, so as shipped every
request buffer is written with bit 42 set.

## Programmed I/O

`xtalk_pio_addr` (`0xc000000000097104`) first tries `xtalk_piotrans_addr`. If that returns zero it allocates a map,
asks it for the address, frees it again on failure and otherwise hands the map back through its fifth argument.

`hub_piotrans_addr` (`0xc000000000062680`) serves only requests that end at or below XIO address `0x1000000`,
through the widget's small window. Flag bit 3 (value 8) on a request ORs bits 61:59 into the result, which makes it
an uncached-accelerated address. The same bit does the same in `hub_piomap_alloc`.

`hub_piomap_alloc` (`0xc000000000062214`; XIO address, byte count, largest count, flags):

- returns zero when the byte count is below the largest count;
- returns the widget's small-window map when the request ends at or below `0x1000000`;
- otherwise returns zero if the request crosses a 512 MiB boundary;
- reuses a big window already in use as fixed for the same widget and the same address above bit 28, counting
  references;
- else takes a free one of windows 0 to 5. With flag bit 0 (fixed) at most five windows may be fixed; the sixth
  request gets zero. With none free, a request with flag bit 0 or bit 1 (no sleep) gets zero and any other sleeps
  until a window is freed;
- writes the entry as `widget << 8 | (XIO address >> 29) & 0x1f` (memory space, bit 12 clear) and reads it back. The
  window's kernel address is `0x9200000020000000 + (NASID << 33) + (window << 29)`.

`hub_piomap_addr` (`0xc000000000062618`) returns zero unless the range lies inside the map, else the window address
plus the XIO address modulo the window size. `hub_piomap_free` (`0xc00000000006252c`) does nothing for a
small-window map. For a big window it drops one reference, and on the last writes `0x300` back to the entry, updates
the fixed count and wakes sleepers. `hub_piomap_done` is empty.

A processor access the Bedrock refuses (access bits, no widget) is a bus error; see
[ip35-hub-errors.md](ip35-hub-errors.md).

## Inbound access, DMA addresses and drains

The hub translates nothing for DMA. `hub_dmatrans_addr` returns the physical address it was given,
`hub_dmamap_addr` likewise, so the address a widget issues is the node physical address, node number included, with
XIO address bit 47 clear. The provider does no byte swapping; swapping is the bridge's per-device setting. All three
drain routines are empty. A DMA map is a 16-byte record (vertex, widget number, master, flags); the flags word is 1,
or 5 when the allocation flags have bit 0, and `hub_dmamap_addr` uses bit 1 of it only to warn about re-use.

`hub_dma_enabled` (`0xc0000000000790bc`) returns 1 when the inbound widget access register (`0x400118`) has the
widget's bit set; otherwise it prints "No Inbound access" and returns 0. It only reads the register, so the bit must
already be there from firmware.

`hub_widgetdev_enable` (`0xc000000000078e0c`) sets bit `(widget - 8) * 8 + device` of the inbound device error mask
(`0x400120`) if it is clear. `hub_widgetdev_shutdown` (`0xc000000000078eac`) writes the mask back with that bit
cleared, then walks 15 entries of 32 bytes from `0x400400` (the I/O interface's request table). It acts only on
entries with bit 50 set, comparing the bits from 40 up with the device number before freeing one, so an all-zero
table is left alone. Whether writing a zero clears a mask bit on the chip is unknown: the public header describes
write-one-to-set. A write and read-back of the register on a Bedrock would settle it.

## Widget reset and link reset

`xwidget_gfx_reset` resets the crossbar link and then calls `hub_widget_reset` (`0xc000000000079180`; node vertex,
widget). That routine looks at the eight PIO read table entries `0x400308` to `0x400340`. For each valid one (bit
63) whose held address has the widget in bits 31:24, it writes 0 to the entry, writes `index | 0x10` to
`0x400388`, and asserts if bit 4 still reads set afterwards. It then rewrites the widget's request buffer with 3
credits, mode 2.

`xbow_reset_link` (`0xc000000000099d84`) saves the link's control register, writes 0 to its link reset register
(link base `+0x30`), then reads link status (`+0x10`) every 20 microseconds until bit 31 (link alive) is set. It
gives up with -1 after the time 1000 microseconds of delay takes on the real-time counter. On success it writes the
saved control word back.

## The crossbar

On IP35 the crossbar is the XBridge's widget 0. `xbow_attach` (`0xc000000000097fe0`):

- reads the identification register, forms `part << 4 | revision` and names it ("Xbridge 1.0" for `0xd0001`,
  "Xbridge 2.0" for `0xd0002`); it prints a down-revision warning only for codes below 2;
- writes `0x24` to widget 0 control (register-access and crosstalk error interrupts);
- for each link 8 to 15 that is alive (link status bit 31) and has a widget (auxiliary status bit 5), rewrites link
  control as `(old & ~0x1d0) | 0x3002b`: interrupts for illegal destination, over-allocation, maximum retry,
  transmit retry, request time-out and source time-out;
- allocates an interrupt with `xbow_errintr_handler` as handler and `xbow_setwidint` as set function, and registers
  `xbow_error_handler` for the widget.

`xbow_widget_present` (`0xc0000000000987a0`) returns auxiliary status bit 5, except that a part `0xd100` with a zero
manufacturer field answers 1 for port 15 without reading.

`xbow_errintr_handler` (`0xc000000000098c24`) reads widget control, the clearing status alias (`0x50`), the error
command word and both error address words, then writes the command word to rearm logging. For each link whose status
bit (bit `24 + link - 8`) is set it reads link control, the clearing link status alias and auxiliary status. A
link or widget 0 error it cannot clear ends in a panic, "XIO Bus Error".

The interrupt set function writes the vector, the target widget and the destination address to the two
interrupt destination registers ([xtalk-software.md](xtalk-software.md#6-interrupts-allocation-and-targeting)). On
IP35 the address the hub hands out is `0x800001800090 + (NASID << 39)` for the first processor interface and
`0x800001a00090 + (NASID << 39)` for the second (`0xc000000000062980`), and the target is the Bedrock's own port
number.

## Entry points

The routines of the machine-independent layer read here are thin: each is a 28-byte routine that keeps `ra` in a
16-byte frame, makes one direct call to a `hub_*` routine with the argument registers untouched, and returns that
call's result. Call sites are named only when they lie inside the caller's recorded extent.

- `xtalk_piomap_alloc` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc000000000097078): allocates a programmed-I/O map for a crosstalk widget by passing the whole request to `hub_piomap_alloc` (0xc000000000062214).
  The delay slot of the call at 0xc000000000097080 is a nop, so every argument register reaches the provider as the caller left it, and its result is returned. There is no conditional branch and no instruction is branch-likely. Callers are `xtalk_pio_addr` (call at 0xc0000000000971a4), `pcibr_piomap_alloc` (0xc00000000009f378) and `kona_attach` (0xc000000000479ac0). Established.
- `xtalk_piomap_free` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc000000000097094): releases a programmed-I/O map; the only work is a call to `hub_piomap_free` (0xc00000000006252c).
  The call is at 0xc00000000009709c with a nop delay slot, and `v0` comes back unchanged from the provider. The same three routines that allocate a map through `xtalk_piomap_alloc` also reach this one: `xtalk_pio_addr` (call at 0xc0000000000971ec), `pcibr_piomap_free` (0xc00000000009f470) and `kona_attach` (0xc000000000479cd0). No instruction is branch-likely. Established.
- `xtalk_piomap_addr` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc0000000000970b0): turns a programmed-I/O map plus an offset into a kernel address by calling `hub_piomap_addr` (0xc000000000062618).
  Nothing is computed here: the call at 0xc0000000000970b8 follows the 16-byte frame set-up and has a nop delay slot, so a0-a3 are the caller's and the provider's `v0` is returned. It is called from `xtalk_pio_addr` (0xc0000000000971c4), `pcibr_piomap_addr` (0xc00000000009f4c8, which first rewrites the second argument) and `kona_attach` (0xc000000000479ad4). Established.
- `xtalk_piomap_done` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc0000000000970cc): tells the provider a programmed-I/O map is no longer in use, through one call to `hub_piomap_done` (0xc000000000062678).
  The call is at 0xc0000000000970d4, the delay slot is a nop and the result is the provider's. The only caller found in the image is `pcibr_piomap_done` (call at 0xc00000000009f4e4). The frame holds `ra` alone and no instruction is branch-likely. Established.
- `xtalk_dmamap_alloc` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc00000000009722c): the crosstalk entry for creating a DMA map object; it jumps through to `hub_dmamap_alloc` (0xc00000000006274c) with its arguments intact.
  The provider call is the `jal` at 0xc000000000097234. The bridge driver reaches it from `pcibr_dmamap_alloc` (call at 0xc00000000009fb44). Aside from the stack frame for `ra` the routine has no other instruction that reads or writes data, and none is branch-likely. Established.
- `xtalk_dma_enabled` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc000000000097540): asks the hub provider whether DMA is enabled for a widget, by calling `hub_dma_enabled` (0xc0000000000790bc).
  The argument is passed through unchanged (delay slot of the call at 0xc000000000097548 is a nop) and the provider's answer is the result. What `hub_dma_enabled` tests is under [Inbound access, DMA addresses and drains](#inbound-access-dma-addresses-and-drains). The only caller found is `pcibr_dma_enabled` (call at 0xc0000000000a1964). No instruction is branch-likely. Established.
- `xtalk_dmamap_free` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc000000000097248): releases a DMA map object by calling `hub_dmamap_free` (0xc0000000000627cc) with its arguments untouched.
  The call is at 0xc000000000097250 with a nop delay slot, and the provider's `v0` is returned. `hub_dmamap_free` loads the word at +12 of the map, clears bit 0 of it (AND with -2) and stores it back in the delay slot of its call to `kern_free(map)`, so the store happens before the callee runs; the result is whatever `kern_free` leaves in `v0`. `xtalk_dmamap_free` is called from `pcibr_dmamap_alloc` (at 0xc00000000009fcc8 and 0xc00000000009fcfc) and from `pcibr_dmamap_free` (0xc0000000000a0014). The frame holds `ra` only, and no instruction is branch-likely. Established.
- `xtalk_dmamap_addr` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc000000000097264): turns a DMA map and an address into the bus address for the transfer; it forwards both unchanged to `hub_dmamap_addr` (0xc0000000000627f4).
  The call is at 0xc00000000009726c, the delay slot is a nop, and the provider's result is returned. `hub_dmamap_addr` returns its second argument (`a1`) on every path. It reads the word at +12 of the map: when bit 1 (0x2) is clear it sets that bit and stores the word back; when bit 1 is set and bit 2 (0x4) is clear it logs "%v: hub_dmamap_addr re-uses dmamap." through `cmn_err` at level 4 with the word at map +0 (the string is at 0xc000000001524f08, pool word at gp-22568 plus 16); when both are set it does nothing. The only caller found is `pcibr_dmamap_addr` (call at 0xc0000000000a0340). No instruction in this routine is branch-likely. Established.
- `xtalk_dmamap_list` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc000000000097280): maps a scatter list for DMA by handing the whole request to `hub_dmamap_list` (0xc000000000062850).
  The call is at 0xc000000000097288 with a nop delay slot. `hub_dmamap_list` has the same body as `hub_dmamap_addr` read for `xtalk_dmamap_addr` except for its message: it tests and sets bit 1 of the word at map +12, warns about bit 2 with "%v: hub_dmamap_list re-uses dmamap\n" (at 0xc000000001524f30, pool word plus 56) and returns `a1` on every path. The only caller found is `pcibr_dmamap_list` (call at 0xc0000000000a0518). Frame 16 bytes, no branch-likely instruction. Established.
- `xtalk_dmamap_done` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc00000000009729c): tells the provider a DMA transfer through a map has finished, via `hub_dmamap_done` (0xc0000000000628ac).
  The call is at 0xc0000000000972a4, the delay slot is a nop and the result is the provider's. `hub_dmamap_done` reads the word at map +12: when bit 1 (0x2) is set it clears it and stores the word back; when bit 1 is clear and bit 2 (0x4) is set it returns without a store; when both are clear it logs "%v: hub_dmamap_done already done with dmamap\n" (at 0xc000000001524f58, pool word at gp-22568 plus 96) through `cmn_err` at level 4 with the word at map +0. It sets no result register of its own. The only caller found is `pcibr_dmamap_done` (call at 0xc0000000000a0904). No instruction is branch-likely. Established.
- `xtalk_dmatrans_addr` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc0000000000972b8): the crosstalk entry for a direct (map-less) DMA translation; it calls `hub_dmatrans_addr` (0xc0000000000628fc).
  The call is at 0xc0000000000972c0 with a nop delay slot. `hub_dmatrans_addr` is two instructions, a return and a copy of its third argument into the result register, so the value comes back unchanged and the translation is the identity on it. The callers found are `pcibr_directmap_init` (call at 0xc00000000009e790) and `pcibr_dmatrans_addr` (0xc0000000000a09c0). The frame holds `ra` only and no instruction is branch-likely. Established.
- `xtalk_dmatrans_list` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc0000000000972d4): the crosstalk entry for a direct DMA translation of a scatter list; it calls `hub_dmatrans_list` (0xc000000000062904).
  The `jal` to the provider is at 0xc0000000000972dc and its delay slot is a nop. `hub_dmatrans_list` has the same two instructions as `hub_dmatrans_addr` (a return and a copy of `a2` into the result register), so a list translation also hands back the caller's third argument unchanged. `pcibr_dmatrans_list` is the only direct caller (call at 0xc0000000000a0da0). Apart from the return there is no branch, and no instruction is branch-likely. Established.
- `xtalk_dmamap_drain` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc0000000000972f0): asks for the DMA writes through a map to be drained; it calls `hub_dmamap_drain` (0xc00000000006290c) and does nothing else.
  The call is at 0xc0000000000972f8 with a nop delay slot. `hub_dmamap_drain` is `jr ra` followed by a nop: this hub provider does no work to drain a map and leaves `v0` as it was. The only caller found is `pcibr_dmamap_drain` (call at 0xc0000000000a10d0). The frame holds `ra` only and no instruction is branch-likely. Established.
- `xtalk_dmaaddr_drain` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc00000000009730c): the drain entry for a DMA address range; it calls `hub_dmaaddr_drain` (0xc000000000062914).
  The provider is reached by the `jal` at 0xc000000000097314, whose delay slot holds a nop, so the range arguments pass straight through. `hub_dmaaddr_drain` is a bare return followed by a nop: on this hub nothing is flushed for an address range, and the routine never sets `v0`. `pcibr_dmaaddr_drain` is the only direct caller (its call is at 0xc0000000000a110c). There is no branch except the return, and none is branch-likely. Established.
- `xtalk_dmalist_drain` (`6.5.30/unix.IP35`, occupies 28 bytes at address 0xc000000000097328): the drain entry for a DMA scatter list; it calls `hub_dmalist_drain` (0xc00000000006291c).
  The call is at 0xc000000000097330 with a nop delay slot. `hub_dmalist_drain` is `jr ra` and a nop, so it drains nothing and does not write `v0`. The only caller found is `pcibr_dmalist_drain` (call at 0xc0000000000a1144). The frame holds `ra` only and no instruction is branch-likely. Established.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | Offsets used here: [Provider start-up](#provider-start-up) to [The crossbar](#the-crossbar); layouts on the Bedrock II and XBridge pages linked at the top |
| reset values | The kernel writes translation entries 0 to 6 and the request buffers itself. It relies on firmware for inbound access ([Inbound access](#inbound-access-dma-addresses-and-drains)) and outbound access, which it saves and restores. Silicon power-on values: unknown; a read before firmware runs would settle them |
| bring-up sequence | [Provider start-up](#provider-start-up), then discovery ([xtalk-software.md](xtalk-software.md#51-the-kernel-on-ip27-and-ip35)) and [The crossbar](#the-crossbar) |
| interrupts | [The crossbar](#the-crossbar); handles and connect are in [interrupts.md](interrupts.md) |
| DMA and descriptor formats | [Inbound access, DMA addresses and drains](#inbound-access-dma-addresses-and-drains); there are no descriptors at this layer |
| byte order | [Inbound access, DMA addresses and drains](#inbound-access-dma-addresses-and-drains) |
| error behaviour | [Programmed I/O](#programmed-io), [The crossbar](#the-crossbar), [ip35-hub-errors.md](ip35-hub-errors.md) |
| timing and ordering | Link reset poll in [Widget reset and link reset](#widget-reset-and-link-reset); translation entries are read back after writing; outbound access is zero while request buffers change |
| revision differences | No hub routine read here tests a Bedrock revision. The crossbar naming and warning by revision are in [The crossbar](#the-crossbar) |
| software expectations | The whole page |
| pixel formats and arithmetic | Not applicable: an I/O transport layer |
| algorithms | Big-window allocation in [Programmed I/O](#programmed-io) |
| errata and driver workarounds | Forced fire-and-forget and the single widget 0 credit, in [Provider start-up](#provider-start-up); the port 15 case in [The crossbar](#the-crossbar) |
| board wiring | The Bedrock's crossbar port is read from widget control bits 3:0; per-machine values are in the QEMU Bedrock page |

Checklist: complete

## Cold read

Last read at a2969b8 on 2026-12-28: the start-up writes, window allocation, DMA addressing, access registers, resets
and crossbar attach were missing and are now above; 3 hardware-only gaps remain.

Hardware-only: whether a zero written to the inbound device error mask clears a bit; the power-on values of the
access, translation and request buffer registers; and how long a real link takes to come back after a link reset.

Model source read: `hw/misc/sgi-bedrock-io.c` and `hw/misc/sgi-xbridge-xbow.c` on `sgi-origami` at `bd78d032e02e`.
The translation entries, request buffers, access registers and link reset fit what the kernel does. Differences an
implementer should know:

- The device error mask is write-one-to-set, so the shutdown write clears nothing.
- `0x400388` stores what is written, so bit 4 would read back set and IRIX would assert. It is reached only if a
  read table entry has bit 63 set, and the model never sets one.
- A link with a widget reports alive throughout a link reset, so the poll passes at once.

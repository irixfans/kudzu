# O2 GBE: two-wire buses, flat-panel timing words and the dual-channel option

GBE is the display back end of the O2 (IP32), also called the graphics back end, the O2 display chip or `CRM` in IRIX names, and driven by `gbefb` on Linux and `crmfb` or `gbe` on the BSDs. IRIX names its second revision Arsenic. It scans a frame buffer held in main memory out to the monitor or flat panel, holds the video timing generator, colour and gamma maps and hardware cursor, and takes video capture data.

This page is what the IRIX kernel and X server do with it, plus what a model or driver needs that they depend on. The register header, the full register list and the display timing study are in the crime repository: [GBE pages](https://github.com/jamesbraid/crime/blob/main/devices/gbe/README.md) ([registers](https://github.com/jamesbraid/crime/blob/main/devices/gbe/registers.md), [display timing](https://github.com/jamesbraid/crime/blob/main/devices/gbe/gbe.md), [1600SW flat panel adapter](https://github.com/jamesbraid/crime/blob/main/devices/gbe/flat-panel-1600sw.md)). What the kernel does with each register is also listed in [kernel register use](../kernel/hardware-register-use.md#o2-gbe-display-back-end).

Labels follow [AGENTS.md](../../AGENTS.md): established, inferred, unknown. Offsets are relative to the GBE register block, which starts at physical `0x16000000` (established: GBE 1.1 specification PDF page 34; Linux and OpenBSD use the same base).

## Sources and routines

The kernel routines are in IRIX 6.5.30 `usr/cpu/sysgen/IP32boot/crime.a`: `crime.o` (the start-up caller), `crime_init.o` (timing) and `crime_i2c.o` (two-wire and option routines). Their entry offsets and sizes match the symbol tables, and the 6.5.22 readings of [crime_init.o](ip32/readings/6.5.22-crime.a-crime_init.o.md) and [crime_i2c.o](ip32/readings/6.5.22-crime.a-crime_i2c.o.md) show the same stores. PDF page numbers below are of the GBE ASIC specification for revision 1.1.

| Role | Routine (6.5.30 object) | Entry | Bytes |
|---|---|---|---|
| start-up caller that runs the option probe | `crime_earlyinit` (`crime.o`) | `0x4e64` | 1280 |
| timing routine | `gbeSetTimingRegs` (`crime_init.o`) | `0x498` | 1244 |
| start-up run of the timing routine | `gbeRun` (`crime_init.o`) | `0x1510` | 192 |
| option probe | `i2cfp_DualChannelProbe` (`crime_i2c.o`) | `0x19c0` | 196 |
| option command | `i2cfp_DualChannelCommand` (`crime_i2c.o`) | `0x1a84` | 32 |
| option port read and write | `i2cfp_PortRead` / `i2cfp_PortWrite` (`crime_i2c.o`) | `0x1870` / `0x18f8` | 136 / 128 |
| bus start condition | `i2_start` (`crime_i2c.o`) | `0x1aa4` | 328 |

## Register map

The full map is in the crime [register list](https://github.com/jamesbraid/crime/blob/main/devices/gbe/registers.md). The blocks, established from the specification's map (PDF page 34) and the kernel's stores: control at `0x0` to `0x14` (CTRLSTAT, DOTCLK, I2C, SYSCLK, I2CFP, DEVICE_ID), video timing `VT_0` to `VT_19` at `0x10000` to `0x1004c`, overlay `0x20000` to `0x20008`, frame buffer `0x30000` to `0x3000c`, display-ID `0x40000` and `0x40004`, window-ID table `0x48000`, colour map `0x50000`, colour-map FIFO count `0x58000`, gamma map `0x60000`, cursor `0x70000` and `0x78000`, and video capture from `0x80000` ([video capture](https://github.com/jamesbraid/chips/blob/main/devices/gbe/video-capture.md)). All accesses are 32-bit and uncached (PDF page 34).

Inferred (PDF pages 36 to 46), the fields the sections below use:

- CTRLSTAT: revision 3:0, monitor sense 4 (read-only), ten auxiliary pins with a data bit at `6 + 2n` and an active-low output enable at `7 + 2n`, flat-panel half-clock phase 26, composite sync polarity 27, clock source 29:28 (0 external TTL, 1 external differential, 3 PLL).
- DOTCLK: M 7:0, N 13:8, P 15:14, bit 20 run or bypass, out-of-range 22, out-of-lock 23.
- Plane size words (`FRM_0`, `OVR_0`): right-hand tile in 32-byte units 4:0, whole tiles 12:5; `FRM_0` 14:13 is the depth (0, 1, 2 for 8, 16, 32 bits). `FRM_1` 31:16 is the height. Plane controls (`OVR_1`, `FRM_2` and their shadows `OVR_2`, `FRM_3`): list pointer 31:5, DMA enable bit 0.
- DID: table address bits 31:16 in 15:0, enable bit 16.
- CMFIFO: free entries in 5:0.

## Reset values

Inferred, from the specification (PDF pages 36 to 47): CTRLSTAT has chip revision 1, every auxiliary pin pair an input and clock source 0; DOTCLK is 0; both two-wire control bits are 1; DEVICE_ID reads `0x666`; VT_0 has the freeze bit set; and the timing, plane, display-ID and cursor position registers are 0. The kernel unfreezes VT_0 only when the freeze bit reads set, which matches. The window-ID, colour, gamma and cursor glyph RAMs have no stated reset value, and neither does CTRLSTAT bit 4 (monitor sense) or DOTCLK bits 22 and 23: unknown, would be settled by a read before the first write on a powered-up machine. Reset values on revision 2 are unknown; a revision 2 specification would settle them.

## Two-wire buses

Established: the bit-banged bus routines take a bus selector. Selector 1 drives the GBE register at offset `0x10`, the flat-panel two-wire bus. Every other selector drives the register at offset `0x08`, the monitor bus. The GBE 1.1 specification names them `I2CFP` at `0x10` and `I2C` (the CRT bus) at `0x08` (PDF page 34). Checked: `i2_start` (`crime_i2c.o`, `0x1aa4`) branches to the `0x10` register when its selector is 1 and uses `0x08` otherwise.

Established (`i2_start`, `i2_stop`, `i2_sendbyte`, `i2_sync_clk` in `crime_i2c.o` at `0x1aa4`, `0x1c38`, `0x1e50`, `0x1da0`): bit 0 is data and bit 1 clock. A written 1 pulls the line low, a written 0 releases it, and a read returns 1 for a low line. A start writes 0, 1, 3; a stop writes 2, 3, 1, 0.

Established: a start condition writes 0 to the bus register, then polls bit 1 of that register until it reads clear. The poll makes at most 60 delays (checked: `i2_sync_clk`, `0x1da0`, tests bit 1 and gives up after 60 one-microsecond delays). It then writes 1 and 3, with a delay after each write. The hardware polarity follows from the specification's open-collector drivers (PDF page 22) only by inference.

Established: a byte read is a start with the address ORed with 1, one byte received, then a stop. A byte write is a start with the address, one byte sent, then a stop. Each helper returns 1 on success and 0 when the start or the byte transfer fails. It issues the stop either way.

## The option probe

Inferred: the option is a second output channel for flat-panel and dual-head configurations. The kernel talks to it through an 8-bit port on the flat-panel bus. The write address is `0x7e`, the read address is `0x7f`, and the seven-bit address is `0x3f`. The shipped software uses the port only to identify the option and to send a one-byte command. The dual-channel diagnostic `usr/sbin/Confidence/dualchannel` also writes the port (established, addresses `0x405c38` and `0x405d3c`): it writes a control byte ORed with `0x70`, bits 1:0 are a display mode, and `load_testmode` shifts a 9-bit word out on bit 3 (data) with a clock on bit 2, then pulses bit 3, which looks like a load strobe (inferred). What receives that word is unknown; a schematic of the option board would settle it.

Established, in order (checked: `i2cfp_DualChannelProbe`, `crime_i2c.o` at `0x19c0`, matches each step below, with the read address `0x7f` formed by ORing 1 into `0x7e` in `i2cfp_PortRead`):

1. Read the port into byte A. If the read fails, the probe returns 0 and stops, so no option is fitted. A later read or write that fails is not noticed. A failed later read leaves the stack byte it would have filled unchanged. A board with no option therefore needs nothing to acknowledge address `0x7e`.
2. Write `0xff` and read the port. Keep bits 6 and 5 of the byte as the high two bits of a four-bit id.
3. Write `0x7f` and read the port. Keep bits 6 and 5 as the low two bits. The id is high shifted left 2, ORed with low.
4. Write byte A back with `0x70` ORed in. This is the byte from step 1, not a new read.
5. Store 1 in the kernel word that holds the current bus selector, and return the id plus one.

Established: the word that step 5 sets is at `.sdata` offset 4 of `crime_i2c.o`, starts at 0 (the monitor bus) and has no other store in that object. The monitor EDID reader passes it to the bus start routine and the bus reset compares it with 1, so after a successful probe those routines drive the flat-panel bus.

Established, in `crime_earlyinit`: the return value is stored in a kernel variable here called "installed" (`crm_dc_board_installed` in the symbol table). It is 0 without the option and the id plus one, from 1 to 16, with it. When installed is non-zero the same routine also sets the number of monitors (`crm_num_monitors`) to 2. Checked at `crime.o` offsets `0x521c` to `0x5230`.

Inferred: the four-bit id is wired to the port so that writing bit 7 set reads back its high pair and writing bit 7 clear reads its low pair. Only that exchange is what a model of the port has to answer.

## Option command

Established: when installed is non-zero, the timing routine first sends a command byte to the option port through the command routine. The byte is `0x7f`, or `0xff` when the pixel clock in the video timing record is greater than 100000 kHz. A clock of exactly 100000 sends `0x7f`. This applies to the default set-up and to set-ups 130 and 131 below. It does not apply to set-up 132.

## Board description bytes

The timing routine's second argument is the board record that `crimeInitInfo` and `crmInitialize` fill. It is not the video timing record, which the board record points to at `+48`.

- `+32` and `+34`, halfwords: width and height. `+47`: frame-buffer pixel depth, `0x20` meaning 32-bit (established, `gbeSetTimingRegs` `0x750` to `0x7a0`).
- `+40`: the board strap, `+42`: the chip revision (established, `crimeInitInfo` in `crime_init.o`).
- `+46`: the flat-panel type that `crime_i2cFpProbe` returns (established, `crimeInitInfo` stores it at `0x36c`): `0x82` (130) is the Presenter 1024 adapter, `0x83` (131) the Presenter 1280 adapter, `0x84` (132) the 1600SW, and anything else is a CRT. The probe is described on the [flat panel page](https://github.com/jamesbraid/crime/blob/main/devices/gbe/flat-panel-1600sw.md).
- `+45`: the two-channel layout flag. `crmInitialize` (`crime.o` `0x6e4`) copies it from byte 54 of the caller's initialisation record only when the dual-channel option is fitted (`0x750` to `0x760`), and forces it to 0 when physical memory is 8192 pages or fewer (`0x778`). When it is non-zero `crmInitialize` doubles the board height and sets `crm_dual_channel` (`0x9ac` to `0x9c0`), and the timing routine halves it again for the frame-size register. Inferred: it marks a two-picture frame buffer, not interlace, although earlier readings called it the interlace flag and the [format unit](../../formats/gbe_board/format.toml) still names it `BOARD_INTERLACE_OFF`.

## Flat-panel timing words

Established: the timing routine chooses one of four flat-panel set-ups from byte 46. Checked: every value in the table below, the option adjustment `d`, the command byte test and the 130, 131 and 132 constants match `gbeSetTimingRegs` (`crime_init.o`, `0x498`). The three registers are `VT_10`, `VT_11` and `VT_12` (PDF pages 39 and 40: `fp_hdrv`, `fp_vdrv` and `fp_de`, each with an on field in bits 23:12 and an off field in bits 11:0).

In the table, `W` and `H` are the active width and height from the video timing record. `d` is 2 when installed is below 9 (option ids 0 to 7) and 0 otherwise. Each field is masked to 12 bits before it is shifted or stored. Values for 130 and 131 are fixed and do not depend on the record.

| Set-up | `+0x10028` FP_HDRV | `+0x1002c` FP_VDRV | `+0x10030` FP_DE |
|---|---|---|---|
| default, no option | `0xfff` | `0x1fff` | `0xffffff` |
| default, option fitted | `(W + d) << 12 \| d` | `(H + 1) << 12 \| 1` | not written |
| 130, no option | `1025` | `769 \| 0x1000` | `806 \| 771 << 12` |
| 131, no option | `1281` | `1025 \| 0x1000` | `1065 \| 1024 << 12` |
| 130 or 131, option fitted | as the default, option fitted | as the default, option fitted | not written |
| 132 | `1600` | `1025 \| 0x1000` | not written |

The 132 row is the only one for that set-up, with no split by installed value. These are the values the kernel writes. The specification defines them only as compare points that set and clear three output signals (PDF pages 39 and 40), so what a panel does with them depends on the adapter board.

Established: the timing routine writes the packed words with the high field in bits 23 to 12 and the low field in bits 11 to 0. Inferred, from the specification (PDF pages 39 and 40): the high field is the "on" position and the low field the "off" position of each flat-panel drive signal, in dot clocks for `fp_hdrv` and `fp_de` and in lines for `fp_vdrv`.

## The timing flag word and the two-channel blank words

Established, set-up 132 only: the routine rewrites the timing flag word at `+0x10018` as the old value masked with `0x7d`, ORed with `v`. The mask clears bits 1 and 7 and everything above bit 7 (`andi 0x7d`, `crime_init.o` `0x954`); `VT_6` defines only bits 0 to 6 (PDF page 39). Bit 1 is `vt_vdrv_low`, which forces vertical sync low, so `v` = 2 stops the CRT's vertical sync while the panel runs. Inferred: that is monitor power saving. The routine looks up the kernel option `crt_option` (name at `.rodata` `0x10`): `v` is 0 when its value starts with `1`, else 2. When the lookup returns nothing the routine would use a stack word it never stores, but the IP32 kernel's option table has a `crt_option` entry, so the lookup always succeeds and an unset option gives `v` = 2 (established, [the 1600SW page](https://github.com/jamesbraid/crime/blob/main/devices/gbe/flat-panel-1600sw.md#registers-written-for-a-0x84-panel)). PROM 4.18 defaults `crt_option` to `1`, which keeps the CRT on.

Established: when installed is below 9 and byte 45 is non-zero, the routine writes the vertical blank word at `+0x10010` as `H << 12 | 0xfff` and the horizontal blank word at `+0x10014` as `W << 12 | 0xfff` (`0x55c` to `0x59c`). The same byte halves the frame height in the frame-size register. Because byte 45 is set only with the option fitted, this case does not occur on a board without it. Before that test the routine always writes both words from the video timing record, as [CRT timing words](#crt-timing-words) describes.

Inferred: the horizontal delay `d` differs by option id because two families of the option need different delays.

## Display set-up outside the timing words

The sections below cover what the O2 kernel and the O2 X server display module do to the GBE block apart from the flat-panel words: identity and clock select, the stop and blank sequences, the window-ID table, the display-ID tables that describe scan-out bands, the tile lists, colour-map writes, line interrupts, dot-clock coefficients and the hardware cursor.

These come from a reading of the IRIX 6.5.30 IP32 kernel objects and the X server display module (`crm.so`). The crime [display timing page](https://github.com/jamesbraid/crime/blob/main/devices/gbe/gbe.md) reads the same module separately and gets the same window-ID tables, display-ID layout and colour-map writes.

### Identity, clock select and blanking

Established (probe routine): the kernel accepts a GBE only when the identity word at offset `0x14` reads `0x666`. It then writes CTRLSTAT as `0x30000000`: clock source 3, which is the internal PLL, with every pin pair set to output driving 0. It writes 0 to VT_XY only when that word's bit 31 reads 1. A device with any other identity is left alone. Checked: `gbeProbe` (`crime_init.o`, `0x0`). The specification puts `DEVICE_ID` at `0x14`, `CTRLSTAT` at `0x0` with the clock select in bits 29:28 (`11` is the internal PLL) and `VT_0` at `0x10000` with the freeze bit at bit 31 (PDF pages 34, 36 and 38).

Established (board-information routine): the kernel rewrites CTRLSTAT as its old value with the clock source kept, plus `0x000aa000`. Bits 13, 15, 17 and 19 set make IO_3 to IO_6 inputs, and their data bits are 12, 14, 16 and 18. The kernel reads those four data bits, with the bit at 12 as bit 0, as a board strap. When the strap reads 0, the kernel selects the alternative gamma table; otherwise it does not. CTRLSTAT bits 3:0 read back the chip revision: 1 is the GBE 1.1 part.

Established (blank and unblank; checked: `gbeBlankScreen`, `crime_init.o`, `0x15d0`): blanking writes `0x000aa000`, which selects clock source 0, the external TTL input. The board does not drive that input. Unblanking writes `0x300aa000`. Inferred: blanking deselects the clock and does not change any timing register.

Published `gfxinfo` output from 56 O2s of several CPU types shows board number 2 and GBE revision B, so IO_4 reads 1 and the other three read 0 ([crime board strap](https://github.com/jamesbraid/crime/blob/main/devices/gbe/README.md#board-strap-and-errors)). A model should read 2; strap 0 makes IRIX load the reversed gamma table. Unknown: the meaning of other codes and what IO_0 to IO_2 and IO_7 to IO_9 drive; no shipped software or published source depends on them, and a board schematic would settle it.

### Stopping scan-out

The three controls sit at `0x3000c` (frame), `0x20008` (overlay) and `0x40004` (display ID). Their DMA enables are frame bit 0, overlay bit 0 and display-ID bit 16.

Established (stop routine; checked: `gbeStop`, `crime_init.o`, `0x16fc`, including the 20,000-iteration polls at 10 microseconds and the `0x20` addition): the kernel saves the three controls and clears their enables. The specification names them `FRM_3` (`0x3000c`), `OVR_2` (`0x20008`) and `DID_SHADOW` (`0x40004`), each copied into its live twin at the start of blanking (PDF pages 42 to 44). If the saved overlay enable was clear, it stops there. Otherwise it polls the live readback of the three enables, up to 20,000 times at 10 microseconds, until all three read clear. It then writes the frame control back with its enable clear and `0x20` added. It polls the live frame control, up to 20,000 more times, until it equals the value written. The overlay and display-ID controls stay cleared and are not written back.

Inferred: the pointer field of the frame control starts at bit 5, so adding `0x20` moves the pointer by one unit. A changed live value shows that a blanking edge has passed.

Established (early stop, used before the kernel returns to the PROM): the same three enables are cleared, each write followed by a bus flush. Polling is capped at 400,000 reads. Each control gets `0x20` added and the live readbacks are polled until they equal the new values. VT_XY is written `0x80000000`, which freezes it, and bit 20 of DOTCLK is cleared with the other bits kept. The sequence is skipped when the live overlay and frame enables and the display-ID enable are all clear at entry.

### Window-ID table

Established: the window-ID table is at `0x48000`, one 32-bit word per window index, `0x48000 + 4 * index`. The specification's register map agrees: `WID[0..31]` at `0x48000` to `0x4807c` (PDF page 34). An index of 32 or more is rejected. The kernel writes entry 0 with 3 at text-port set-up.

Established: the X module writes one of four tables at start-up, chosen by the chip revision (a revision below 2 takes the first pair, 2 or more the second) and by whether the frame buffer is 16 bits deep. Each entry's value is below. Every entry has buffer code 3.

| Table | Entries (index: value) |
|---|---|
| revision 1, 16-bit (8) | 0 `0x203`, 1 `0x1e3`, 2 `0x1c3`, 3 `0x1a3`, 4 `0x183` (indexed 8-bit, map groups 16 to 12); 5 `0x00b` (RG3B2); 6 `0x007` (indexed 12-bit); 7 `0x013` (RGB5) |
| revision 1, 24-bit (10) | 0 to 7 as above; 8 `0x577` (RGB8, group 11, gamma disabled); 9 `0x017` (RGB8, group 0) |
| revision 2, 16-bit (9) | 0 to 5: indexed 8-bit with groups 18 to 23 (`0x243`, `0x263`, `0x283`, `0x2a3`, `0x2c3`, `0x2e3`); 6 `0x00b`; 7 `0x007`; 8 `0x013` |
| revision 2, 24-bit (11) | 0 to 6 as the revision 2 16-bit table; 7 `0x007`; 8 `0x013`; 9 `0x577` (RGB8, group 11, gamma disabled); 10 `0x017` |

Inferred, from the values and a 32-bit compare mask of `0x7fc` that the X module uses: bits 1:0 are the buffer code, bits 4:2 the pixel type (0 indexed 8-bit, 1 indexed 12-bit, 2 RG3B2, 4 RGB5, 5 RGB8), bits 9:5 the colour-map group and bit 10 the gamma disable. The specification's window table (PDF page 16) has the same layout, with bits 1:0 buffer (01 lower half, 10 upper half, 11 both), 4:2 type (0 I8, 1 I12, 2 RG3B2, 3 RGB4, 4 RGB5, 5 RGB8), 9:5 colour-map group, 10 gamma disable and 12:11 an auxiliary flat-panel output code. Bit 10 is established from the kernel, which clears it before a write when the alternative gamma table is in use.

Established (retrace handler): an entry with buffer code 0 is skipped by the buffer flip, and entries with code 1 or 2 are exchanged on a swap. Inferred: this is a front-back flip with no change to the frame pointer.

### Display-ID tables as the X module fills them

Established (table builder): the X module keeps up to three 64 KiB display-ID tables. The 32 windows are merged into horizontal bands of lines that cross the same rectangles.

Each band has one frame entry, a 32-bit word `block << 19 | offset << 11 | yend`, where `yend` is the band's last line, counted from 0 at the first active line. Each band also has one line table, with one 16-bit entry per rectangle, `index << 11 | xend`, where `xend` is the rectangle's last column. Entries are sorted by `xend` when a band has two or more rectangles. When the screen is narrower than the display, the list is cut after the entry that reaches the last display column and clamped to it.

Established (layout): the frame table starts at byte 0 and holds up to 2048 entries in blocks 0 to 15, each block being 512 bytes. Line tables start at byte `0x2000` (block 16) and are packed back to back in 16-bit units inside 512-byte blocks. When a table would pass entry 256 of a block, packing restarts at the next block. Block 128 ends the table; on reaching it the X module prints a warning and ends the table early.

Established: the last band covers every line below the screen. Its line entry has `xend` 2047 and display ID 5 (value `0x2fff`) on revision 1, or 6 (`0x37ff`) on revision 2. Its frame entry has `yend` 2047. Those display IDs are the RG3B2 window-ID entries above.

Established: the X module ends each visible line's last entry at the last active column (width minus 1), not at 2047. Inferred: the display stops reading a line table at the end of the active line, so an `xend` at or past the last active pixel ends the line either way. The reading gives no source for the comparison the hardware makes. Unknown: whether the hardware also accepts an `xend` short of the active width when no later entry follows.

### Tile lists

Established (list builder): the kernel keeps one 0x600-byte block per GBE. A tile number is the physical tile address masked to 13 bits (`0x1fff`), so tile bases lie below 512 MiB of bus address.

- Overlay lists (`+0x120` and `+0x160` in the kernel block): contiguous 16-bit tile numbers, two copies, the second starting half way down for two-channel layouts (`crm_dual_channel`).
- Frame-buffer lists (`+0x200` and `+0x300`): `ceil(width / (512 / bytes per pixel))` tile numbers per row, one row per 128-line tile row, with the second list starting half way for two-channel layouts.
- The lists are read whole into on-chip RAM at the start of vertical blanking; the specification gives 128 entries for the frame list and 32 for the overlay (its block diagram shows 64). A zero overlay entry fetches nothing and reads as transparent; the specification does not say what a zero frame-list entry does (inferred, PDF pages 14, 16 and 17).
- `+0x0a0`: 64 entries, each one tile number in the high halfword of a word.
- `+0x400` and `+0x500`: a second pair of frame lists for tile-flip swaps. `crmInitGbeData` zeroes the block and records their physical addresses (`crime_retrace.o` `0x4e8` to `0x4fc`), and `crimePreblankHandler` rebuilds whichever pair is not on screen before writing its address to `FRM_3` (established, [tile-flip swaps](https://github.com/jamesbraid/crime/blob/main/devices/gbe/gbe.md#tile-flip-swaps-write-unmasked-entries)). The second list of each pair is filled for two-channel layouts only.

Inferred: which list serves which plane, from the sizes and sources. Established: the list loader sets bit 0 of each of the seven pointer words before the words are used as the frame, overlay and display-ID control values. Inferred: bit 0 is the DMA enable of those controls. An entry is the upper 16 bits of the tile's physical address (PDF page 14), so bit 15 is address bit 31. Tile-flip entries copied from the back buffer carry it, a no-ECC alias of the same memory, while rebuilt lists are masked to 13 bits (established, tile-flip swaps). Unknown: whether GBE ignores address bit 31 or decodes the alias; the pixels are the same either way, and a bus trace of a GBE read would settle it.

### Colour-map writes and the FIFO

Established (X module): a colour is one 32-bit store to `0x50000 + 4 * index`, the word `R << 24 | G << 16 | B << 8`. The index is the global entry number, so a window's group base is part of it. The first entry of a group is the group value times 256. Revision 1 group lists start at `0x1000`, `0xf00`, `0xe00`, `0xd00`, `0xc00`, `0xb00` and `0x1100`, which are groups 16 to 12, 11 and 17. Revision 2 lists start at `0x1200` to `0x1700` (groups 18 to 23) and at `0xb00` and `0x1100`.

Established: after 33 writes the X module polls CMFIFO (bits 5:0) until it is at least 48 on revision 2, or 0 or at least 48 on revision 1. It also polls at the start of a list. The stand-alone diagnostics wait for room until the field reads at least 17 on revision 2 (0 or at least 17 on revision 1), and wait for an empty queue until it reads 63 on revision 2 and 0 on revision 1.

Inferred: both revisions count free entries. Revision 2 queues at most 63, so 0 means full and an empty queue reads 63. Revision 1 queues 64, wraps to 0 when empty and also reads 0 when full, which is why its room test accepts 0. Thirty-three writes after a count of at least 48 free cannot overrun 64 entries, by arithmetic.

Established: the X module skips the hardware write of entry `0x1102` (group `0x11`, index 2) while one of its screen flags is non-zero, and keeps only its software copy. The text port draws colour `c` as pixel value `c + 1` and loads it at entry `0x1100 + c + 1`, so entry `0x1102` is the text port's colour 1. Inferred: the skip protects that colour. What sets the flag was not traced.

Unknown: whether the hardware drains writes in strict order. No shipped software reads a colour-map entry back.

### Line interrupts

Established (mode set-up): for a mode with vertical blank start `B` and total lines `T`, the kernel computes line 1 as `B - 32` and line 0 as `B + 4`, reduced by `T` when it reaches `T`. It writes `VT_INTR01 = line1 | line0 << 12`, rewrites it from the interrupt handler on every frame, and parks VT_INTR23 and both lines of an unused display at `0xfff` or `0xffffff`. Inferred: each line number is 12 bits, bits 11:0 for line 1 and 23:12 for line 0, from the shift. The specification agrees: `VT_8` at `0x10020` holds `vt_intr1` in bits 11:0 and `vt_intr0` in bits 23:12, and `VT_9` at `0x10024` holds interrupts 3 and 2 (PDF page 39). Checked: `gbeCacheVtInfo` (`crime_retrace.o`, `0x6c`) stores to `0x10020`, and `crimeRetraceHandler` (`0xb80`) clears the CRIME bit before it rewrites the register.

Established: the handler clears CRIME interrupt bit 16 first and then rewrites the register. CRIME bit `16 + n` is GBE line `n`, so lines 2 and 3 are CRIME inputs 18 and 19. The reading found scheduler code that uses lines 2 and 3, but no shipped graphics object calls it, so a stock session leaves both lines parked at `0xfff`.

GBE has no interrupt clear register: the latch is in CRIME and software clears it there (CRIME 1.5 specification pages 5-18 and 5-22; GBE specification PDF pages 7 and 20). A model sets one latch per frame on the step into the line.

Unknown: whether a line interrupt fires when its line is written equal to the line the beam is on, or when it is written after the beam has passed it. No shipped caller does either; writing a line equal to the beam line and watching the CRIME latch would settle it.

### Dot-clock coefficients

Established (dot-clock write): the kernel clears DOTCLK bit 20, writes the new value with bit 20 set, and waits 11 milliseconds. Inferred: bit 20 runs the PLL or its output. The specification leaves it undefined.

Established (format files): the 26 shipped video format files each name three PLL scalars, M, N and P, in their schema. The values below were read at the offsets the schema gives, as big-endian words. The two-channel and `p` variants repeat their base format's values. Inferred: the output is `20 MHz * M / (N * 2^P)`. The kernel states no reference clock. The GBE 1.1 specification (PDF page 31) states the formula as `fOut = M * fIn / (N * 2^P)` with a 20 MHz crystal as the input, and says M and N are programmed as the value minus one and P as the exponent. The kernel's encoding agrees: `gbeSetTimingRegs` stores `(M-1) & 0xff`, `(N-1) & 0x3f` shifted to bit 8, and `P & 3` shifted to bit 14. The output and difference columns below were recomputed from M, N and P.

| File | M | N | P | VCO MHz | Output MHz | File clock MHz | Difference |
|---|---:|---:|---:|---:|---:|---:|---:|
| 640x480_60 | 5 | 1 | 2 | 100.000 | 25.000 | 25.175 | -0.70 % |
| 800x600_60 | 8 | 1 | 2 | 160.000 | 40.000 | 40.000 | 0.00 % |
| 800x600_72 | 5 | 1 | 1 | 100.000 | 50.000 | 50.000 | 0.00 % |
| 1024x768_60 | 13 | 2 | 1 | 130.000 | 65.000 | 65.000 | 0.00 % |
| 1024x768_70 | 15 | 2 | 1 | 150.000 | 75.000 | 75.000 | 0.00 % |
| 1024x768_75 | 39 | 5 | 1 | 156.000 | 78.000 | 78.750 | -0.95 % |
| 1024x768_96s | 31 | 3 | 1 | 206.667 | 103.333 | 103.503 | -0.16 % |
| 1280x1024_48 | 30 | 7 | 0 | 85.714 | 85.714 | 85.882 | -0.20 % |
| 1280x1024_50 | 9 | 1 | 1 | 180.000 | 90.000 | 89.460 | +0.60 % |
| 1280x1024_60 | 16 | 3 | 0 | 106.667 | 106.667 | 107.245 | -0.54 % |
| 1280x1024_72 | 13 | 2 | 0 | 130.000 | 130.000 | 129.468 | +0.41 % |
| 1280x1024_75 | 27 | 4 | 0 | 135.000 | 135.000 | 135.001 | 0.00 % |
| 1280x492_120s | 16 | 3 | 0 | 106.667 | 106.667 | 107.144 | -0.45 % |
| 1600x1024_48p | 34 | 7 | 0 | 97.143 | 97.143 | 97.219 | -0.08 % |
| 1600x1024_50p | 5 | 1 | 0 | 100.000 | 100.000 | 101.270 | -1.25 % |
| 1600x1024_60p | 38 | 7 | 0 | 108.571 | 108.571 | 108.732 | -0.15 % |

Established (kernel built-in table): 13 populated records carry the same M, N and P as their files, with two exceptions. The stereo record (1280 by 492) carries 27, 5, 0 where its file has 16, 3, 0. The 1600 by 1024 record carries 5, 1, 0, the values of the 50 Hz file, and no record carries the 48 or 60 Hz values. The pixel clock fields, in slot order and in kHz, are 25,175; 40,000; 50,000; 65,000; 75,000; 78,750; 85,882; 89,544; 107,245; 129,468; 135,000; 107,072 for the stereo record; and 101,270.

Why the stereo record differs from its file, and why it says 107,072 kHz where 27, 5, 0 give 108,000 kHz, is not shown by the kernel. The hardware takes only M, N and P.

Established: the shipped formats use small integer coefficients, and the highest shipped format is 135 MHz. Shipped VCO frequencies run from 85.7 to 206.7 MHz. Unknown: whether the hardware locks above 140 MHz. The specification gives 140 MHz as the dot clock limit (PDF page 1), and lists a 1600 by 1200 mode at 162 MHz with an asterisk.

The specification's table of supported modes (PDF pages 32 and 33) gives the 25.175 MHz example as M 146, N 29, P 4, with a VCO column of 100.690 and an output column of 25.172. That row fits the formula once its P column is read as the post-scaler divider (1, 2, 4 or 8) and not the exponent: 20 * 146 / 29 = 100.69 and 100.69 / 4 = 25.17. Its other rows read the same way (85.882 MHz is M 146, N 34, divider 1).  The shipped files carry the exponent, as the table above shows. Inferred.

### Start-up order and frame-size words

Established (timing routine): the kernel keeps bits 15:0 of the dot-clock word, which clears the run bit, writes the timing words, then writes the dot-clock word with the run bit set and waits 11 milliseconds. The timing words are written before the dot-clock value.

Established (start-up sequence, in the order the routine runs):

1. Clear bit 16 of the word at physical `0x14000028`. That is the CRIME hardware interrupt register (offset `0x28`, PDF page 113 of the CRIME 1.5 specification), and bit 16 is GBE line interrupt 0 (`CRIME_INT_GBE0` in NetBSD). Checked: `gbeStartVideoTiming` (`crime_init.o`, `0x974`) masks the doubleword at `0xb4000028` with `0xfffeffff`.
2. Park VT_13 and VT_14 holding `0xffffff`.
3. Write the frame totals, VT_1.
4. Pulse bit 15 of the frame-size word (`+0x30000`) and bit 13 of the overlay-width word (`+0x20000`). Each pulse resets that FIFO.
5. Write the frame, overlay and display-ID controls at `0x3000c`, `0x20008` and `0x40004`.
6. Poll bit 0 of the live readbacks at `0x30008` and `0x20004` until each equals bit 0 of the control just written.
7. Compare `VT_0`, the whole word, with the vertical blank start line number `L`, not shifted (`0xb00` to `0xb5c`). Wait until the word is below `L`, then until it is above it, polling every microsecond. The line is in bits 23:12, so the word is below `L` only during the first `L` dots of line 0. The effect is to wait for the start of a frame, and a model has to let software see those dots.
8. Write VT_13 and VT_14 with their final values.

Established (frame size): the frame-size word takes the width in whole tiles at bits 12:5 and the remainder in 32-byte units at bits 4:0. Its depth code sits at bits 14:13: 2 when byte 47 is 32 (32-bit pixels), else 1. Checked: `gbeSetTimingRegs` stores it at `+0x30000`, the frame-size pixel word at `+0x30004` and the overlay-width word at `+0x20000`. These are `FRM_0`, `FRM_1` and `OVR_0` in the specification (PDF pages 42 and 43), which also gives the FIFO reset bits as bit 15 of `FRM_0` and bit 13 of `OVR_0`, matching the two pulses above. A tile is 256 pixels at 16 bits and 128 at 32 bits. The frame-size pixel word is the height shifted left 16 bits, halved when byte 45 is set. The overlay-width word uses 512-pixel tiles for the 8-bit overlay.

Established (`0x5d8` to `0x5f8`): `VT_7` at `+0x1001c` takes the blank start line in its high field (`vt_frmlock`) always, and in its low field (`vt_f2rf`, the stereo toggle line) when the record's flag word has a bit of mask `0x12` set, else `0xfff`. Inferred: those bits mark stereo formats.

Established (VT_17 to VT_19): the vertical and horizontal parts are built as the register table describes. Where each part sits in its word is inferred from the `0x1000` step that VT_18 adds for one line.

### CRT timing words

Established (`gbeSetTimingRegs` `0x4d8` to `0x5d8`):

- The words at `0x10010` (`VT_4`, vertical blanking) and `0x10014` (`VT_5`, horizontal blanking) are written from the video timing record. `VT_4` takes the blanking end in the low field and start in the high field. `VT_5` takes the end minus 3 in the low field and `(start + total - 5)` modulo the total in the high field, 635 for 640 by 480.
- The word at `0x10018` (`VT_6`) is written 0; only set-up 132 rewrites it.

Inferred (PDF pages 38 to 41): `VT_0` holds the x counter in 11:0, the y counter in 23:12 and freeze in bit 31. `VT_1` holds the x and y maxima. `VT_2` to `VT_5` and `VT_10` to `VT_16` hold an "on" compare in 23:12 and "off" in 11:0 for vertical sync, horizontal sync, the two blanks, the three flat-panel signals, the two pixel enables and the two colour-map write windows. `VT_6` bits 0 to 6 are vsync invert, vsync low, hsync invert, hsync low, composite sync high, composite sync low and stereo signal high. `VT_7` to `VT_9` are below and under [line interrupts](#line-interrupts). `VT_17` to `VT_19` preset the display-ID, cursor and capture counters. A rising edge on the frame-lock input loads `vt_frmlock` into the y counter at the next line end.

### Gamma map

Established (`gbeGmapInit`, `crime_init.o` `0x1478`): entry `i` of the map at `0x60000` takes `i * 0x01010100`, a linear ramp, unless the flag `gbe_gammawar` is set, when the three colour bytes hold `i` with its bits reversed. The flag starts set and is cleared when any strap bit reads 1. The X server's gamma ioctl passes its bytes through the same reversal when the flag is set, and the 1600SW panel switch loads either table ([crime gamma section](https://github.com/jamesbraid/crime/blob/main/devices/gbe/gbe.md#what-the-kernel-loads-into-the-gamma-map-and-the-x-servers-default-gamma)). Inferred: it works around gamma RAM data bits wired in reverse on some configuration.

### Hardware cursor

Established (text-port initialiser): before the screen is blanked the kernel loads the hardware cursor. Colour 1 at `0x70008` is `0xffffff00`, colour 2 at `0x7000c` is `0xff000000`, and the position word at `0x70000` is 0. Glyph words 0 to 31 at `0x78000` to `0x7807c` come from a 32-word table, and words 32 to 63 at `0x78080` to `0x780fc` are 0. The control word at `0x70004` is then 1. Colours use the byte layout red, green, blue, zero, as in the colour map.

Inferred: the 64 words form a 32 by 32 cursor at two bits per pixel, and the text port draws with the first 32 words only.

Inferred (specification PDF pages 17, 18, 21, 22 and 46): words `2k` and `2k+1` are the left and right halves of row `k`, the leftmost pixel in bits 31:30, and value 0 is transparent. An opaque cursor pixel wins over overlay and frame-buffer pixels and skips the gamma map. In crosshair mode (control bit 1) the glyph is ignored and colour 1 is used. The specification places position (0, 0) so that only the glyph's lower-right pixel shows, an offset of (31, 31). Unknown: the width and sign of the position fields (the register table says 16 bits, the text 12, and NetBSD treats them as signed), and how the `VT_18` presets combine with them; writing known positions with a known glyph and reading the screen would settle it.

## Revision 1.1 specification

The GBE ASIC specification for revision 1.1 (18 July 1996) describes revision 1.1 only. Every fact here is from that document and is graded inferred, because a published document is a hint, not a shipped binary. Where the kernel's use agrees with it, the agreement is noted but does not change the grade.

- **Shadow latching** (inferred): each control register is copied into its live twin at the start of blanking. The tile-list pointer is in bits 31:5, so the kernel's stop routine adds `0x20` to see a changed pointer arrive, as the stop section above describes. The display-ID control holds the upper address bits of a 64 KiB table, and bit 16 enables it. It does not hold a list pointer.
- **Tile lists** (inferred): 16-bit entries of 64 KiB tile numbers, read whole into on-chip RAM at vertical blanking. A rewrite during active video takes effect at the next frame. Requests are 512-byte aligned, do not cross an 8 KiB page, and up to eight may be outstanding.
- **Overlay and cursor compositing** (inferred): an opaque cursor pixel wins, then a non-zero overlay pixel, then the normal planes. An overlay value of 0 is transparent. The overlay always indexes the last 256 colour-map entries and always passes gamma. No register carries a colour key, and the hardware has no underlay. This fits the kernel's use: the only overlay code changes a drawable's rendering state, and no shipped code writes a transparent value or an overlay-to-window map.
- **Window-ID entry** (inferred): buffer code 1 is the lower buffer, 2 the upper and 3 both. A change between buffer codes is a buffer swap with no frame-pointer change. The auxiliary code is in bits 12:11 and the colour-map group in bits 9:5. The kernel's compare mask of `0x7fc` leaves out bits 1:0 and 12:11, which fits the buffer and auxiliary codes being excluded from the type comparison.
- **Colour map** (inferred): 4608 entries in revision 1.1, against 6144 in the revision 2 tables the X module uses and in the public Linux driver. The larger map belongs to a later revision.
- **Counter period** (inferred): the counters reset when they equal their maxima, so a stored value N gives a period of N + 1. The kernel writes the exact totals, which would make the programmed frame one clock and one line longer than its format. This points to the totals minus one, but needs a capture to settle.
- **Display-ID runs** (inferred): a line table is a list of 16-bit entries with `xend` in bits 10:0 and the display ID in bits 15:11. The specification asks for the last run to end at 2047, while the X module ends visible lines at the last active column. The reading gives no source for the hardware comparison.

## Byte order, pixel formats and arithmetic

Established (IRIX tile geometry): a tile is 64 KiB, 128 lines of 512 bytes, so 512 pixels wide at 8 bits, 256 at 16 and 128 at 32. Inferred (PDF pages 13 and 14): pixels are big-endian in memory and the lowest address is leftmost. The specification's wording for the order within a 256-bit word can be read either way; a frame-buffer dump beside the picture would settle it. Colour-map and gamma entries are `R << 24 | G << 16 | B << 8`. How a little-endian processor must store pixels and reach registers is on the crime [display timing page](https://github.com/jamesbraid/crime/blob/main/devices/gbe/gbe.md#tile-and-pixel-layout-by-depth-and-what-a-little-endian-processor-stores).

Inferred (PDF pages 13, 16 to 18): window-ID types are I8, I12, RG3B2, RGB4, RGB5 and RGB8 (codes 0 to 5). Short components widen to 8 bits by repeating their bits. The `CM` field joins the colour-map index; direct-colour types with a non-zero `CM` look up each component separately. Cursor pixels bypass gamma, overlay pixels always pass it, and other pixels pass it unless `GM` is set.

## Algorithms

The device-specific computations a driver or model needs are the PLL formula ([dot-clock coefficients](#dot-clock-coefficients)), the display-ID band merge ([display-ID tables](#display-id-tables-as-the-x-module-fills-them)) and the window-ID key: windows with the same pixel format, colour map and gamma setting share one window ID ([crime matching key](https://github.com/jamesbraid/crime/blob/main/devices/gbe/gbe.md#the-window-id-matching-key)).

## Error behaviour

Established (specification register map, PDF pages 34 to 48): there is no error or underrun status for display DMA. The only status bits are the dot-clock out-of-range and out-of-lock bits (22 and 23 of DOTCLK; no IRIX code tests them) and the colour-map FIFO count. Unknown: the response to a tile or table read outside memory, a remainder field of 16 or more, a line table that never reaches its `xend`, and a FIFO reset pulsed while DMA runs. No shipped software does any of these; each needs a hardware test or a specification revision that states it.

## Timing and ordering

The order that matters: timing words before the dot clock runs, an 11 ms wait after setting bit 20, FIFO reset pulses before the plane controls, and shadow registers (`OVR_2`, `FRM_3`, `DID_SHADOW`) copied to the live ones once per frame at the start of vertical blanking (inferred from the specification, PDF pages 42 to 44, and from the kernel writing them only while the beam is short of that line). Unknown: the exact dot of the copy, and whether a write landing on it is taken; writing `FRM_3` at chosen lines and reading `FRM_2` each line would settle it.

## Revision differences

Established: CTRLSTAT bits 3:0 give the revision, 1 for GBE 1.1. IRIX branches on revision 2 for the colour-map FIFO test, the window-ID tables, the colour-map groups and the last display-ID run. Inferred (IRIX's FIFO tests and the Linux driver): revision 2 has a 6144-entry colour map and a 63-entry count, where revision 1.1 has 4608 entries and 64. Other revision 2 registers are inferred from Linux's header ([crime revision 2 section](https://github.com/jamesbraid/crime/blob/main/devices/gbe/gbe.md#revision-2-additions-and-differences)). A revision 2 specification would settle the layouts.

## Software expectations

IRIX does what the sections above describe. Linux `gbefb`, NetBSD `crmfb` and OpenBSD `gbe` use the same register base and fill normal-plane tile lists with physical addresses shifted right 16 bits, leave the overlay and cursor off at set-up, and set DOTCLK bit 20 to start the clock. Linux and NetBSD write `VT_1` with the plain totals. PROM 4.18 runs the same flat-panel probe and drives the 1600SW with its own 50 Hz record. Driver differences are on the crime [display timing page](https://github.com/jamesbraid/crime/blob/main/devices/gbe/gbe.md#what-openbsd-programs-against-the-entries-above).

## Errata and driver workarounds

No erratum sheet for the part is held. The workarounds in shipped code are the [gamma table reversal](#gamma-map) and, in Linux and NetBSD, stopping plane DMA before pulsing the frame FIFO reset. Whether IRIX works around a silicon fault elsewhere is unknown; SGI's GBE revision notes would settle it.

## Board wiring

GBE line interrupt `n` is CRIME interrupt bit `16 + n`. The strap is on IO_3 to IO_6 and reads 2 on every captured board ([identity, clock select and blanking](#identity-clock-select-and-blanking)). The monitor two-wire bus is at `+0x08` and the flat-panel bus at `+0x10`; the dual-channel option answers at 8-bit address `0x7e` and the flat-panel adapters at `0x70`. The external TTL dot-clock input is not driven on a fitted board (inferred from IRIX using that selection to blank). Unknown: the wiring of the other auxiliary pins; a schematic would settle it.

## Unknown

Each needs a real machine or a document not held.

- What the option port's 9-bit word drives, and the ids above the two delay classes. Would be settled by the option board's schematic.
- Whether `VT_1` takes the totals or the totals minus one. The kernel and Linux write the totals, and the specification's reset rule gives a period one longer than written. Measuring the sync period in pixel clocks would settle it.
- Whether the pixel-enable windows of `VT_13` and `VT_14` combine by OR, as the specification says, or AND, as the drivers' values imply. A test of which lines scan out would settle it.
- The `xend` comparison the hardware makes, and whether it accepts a line that ends short of the active width. A malformed table on hardware would settle it.
- The order in which the colour-map FIFO drains. Two writes to one entry and a diagnostic read would settle it.
- Whether the dot clock locks above 140 MHz, the specification's limit (PDF page 1). No shipped format exceeds 135 MHz. A locked-status read at a higher setting would settle it.
- The hardware sense of DOTCLK bit 20 and of bits 22 and 23. The specification calls bit 20 bypass and the drivers call it run. A dot-clock measurement with the bit clear and set would settle it.

Unknown where they arise in the sections above: reset values the specification leaves out, the response to bad DMA addresses and tables, the edge that copies the shadow registers, when a line interrupt fires, the cursor position width, how GBE decodes address bit 31, and what the other auxiliary pins drive.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Register map](#register-map) |
| reset values | [Reset values](#reset-values) |
| bring-up sequence | [Start-up order and frame-size words](#start-up-order-and-frame-size-words) |
| interrupts | [Line interrupts](#line-interrupts) |
| DMA and descriptor formats | [Tile lists](#tile-lists) and [display-ID tables](#display-id-tables-as-the-x-module-fills-them) |
| byte order | [Byte order, pixel formats and arithmetic](#byte-order-pixel-formats-and-arithmetic) |
| error behaviour | [Error behaviour](#error-behaviour) |
| timing and ordering | [Timing and ordering](#timing-and-ordering) |
| revision differences | [Revision differences](#revision-differences) |
| software expectations | [Software expectations](#software-expectations) |
| pixel formats and arithmetic | [Byte order, pixel formats and arithmetic](#byte-order-pixel-formats-and-arithmetic) |
| algorithms | [Algorithms](#algorithms) |
| errata and driver workarounds | [Errata and driver workarounds](#errata-and-driver-workarounds) |
| board wiring | [Board wiring](#board-wiring) |

Checklist: complete

## Cold read

Last read at 8e5964756a78 on 2026-12-28: 12 gaps fixed, 14 hardware-only, 8 model approximations listed below.

- `VT_1`: the model takes it as the period, so the counters run 0 to `max - 1`; the specification's reset rule reads as `max + 1`.
- Pixel enable: the model ANDs the horizontal and vertical windows; the specification says OR.
- Strap: the model's auxiliary inputs default high, so the strap reads 15 where captured boards read 2; IRIX only tests for zero.
- `CTRLSTAT` bit 4 (monitor sense) reads 1.
- `DOTCLK`: the model treats bit 20 as run, sets both status bits for an out-of-range setting, and locks between 80 and 220 MHz with no delay.
- Two-wire reset: both registers reset to 3, which drives both lines low.
- Cursor: the model drops the (31, 31) offset and reads the position as signed 12-bit.
- Tile lists: the model reads up to 4096 entries a plane and applies the zero-entry rule to the frame list too.

The 1600SW port and backlight models and the colour-map FIFO, which the model always reports empty, are covered on the QEMU manual pages. The hardware-only gaps are the ones listed under [Unknown](#unknown).

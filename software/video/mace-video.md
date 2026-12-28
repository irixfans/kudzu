# O2 MACE video: input and output channels, GBE capture, two-wire bus and timer snapshots

The O2's MACE peripheral chip carries the video input and output channels, and a two-wire bus that the video driver uses to program video-port chips. The IRIX video driver also keeps a timer snapshot in the MACE timer block and loads a capture block on the GBE. This page records what the IP32 PROM and the video driver reach on those blocks and what they expect of them. It is also looked for as MVP (Multiport Video Processor, the name the driver and `hinv` use: `Video: MVP unit 0`), MACE video ports, the O2 A/V module's host side, O2Cam ("moosecam") capture and Moosehead video.

The register maps and the behaviour of the hardware are in the chips repository: [the video page](https://github.com/jamesbraid/chips/blob/main/devices/mace_video_out/mace-video.md), [what IRIX programs on capture](https://github.com/jamesbraid/chips/blob/main/devices/mace_video_in/irix-capture.md), the register pages for [input](https://github.com/jamesbraid/chips/blob/main/devices/mace_video_in/registers.md), [output](https://github.com/jamesbraid/chips/blob/main/devices/mace_video_out/registers.md), [two-wire bus](https://github.com/jamesbraid/chips/blob/main/devices/mace_i2c/README.md) and [timer](https://github.com/jamesbraid/chips/blob/main/devices/mace_timer/README.md), [the PROM's A/V setup](https://github.com/jamesbraid/chips/blob/main/software/firmware/ip32/prom-firmware-video-i2c.md) and [the media modules](https://github.com/jamesbraid/chips/blob/main/platforms/ip32/media-modules.md). The kernel's own register use is listed in [kernel register use](../kernel/hardware-register-use.md#o2-mace-video-and-two-wire-bus).

Labels follow [AGENTS.md](../../AGENTS.md): established, inferred, unknown. A fact the IRIX source defines or a shipped binary does is established as software behaviour. Facts that come only from the MACE 2.0 specification (31 May 1996, video chapter 15 July 1996) or the GBE 1.1 specification are graded inferred.

## Sources

- The shipped IRIX 6.5.30 IP32 video driver `mvp.o` (sha256 `214b4dfbf57dcdc0dd7a71ff45ce79ae5ab09f2243076c6338436d9d684c5431`) and `kernel.o`. Addresses below are `mvp.o` text offsets.
- The IRIX 6.5.7 source: its MVP register header (register fields, addresses, two-wire bit meanings) and its IP32 PROM video initialisation. The six PROM constant sets were found unchanged in a shipped PROM (sha256 `11230c353cb14fcc50ede286df228e169e32fc9e5a2206276ae29c259fafb23c`, image offsets `0x5e090` to `0x5e178`).
- The MACE 2.0 specification, whose page numbers below are PDF pages, and the GBE 1.1 specification, section 3.2.8 (PDF pages 47 and 48).

## Window map

The driver stores uncached pointers in its controller record (`mvpreg_init`, `0xbdb0`, record offsets `+0xc0` to `+0xd0`). The IRIX source gives the same physical addresses.

| Block | Physical | Driver pointer | Grade |
|---|---|---|---|
| Input channel 1 | `0x1f100000` | `0xbf100000` | established |
| Input channel 2 | `0x1f180000` | `0xbf180000` | established |
| Output channel | `0x1f200000` | `0xbf200000` | established |
| GBE capture block | `0x16080000` | `0xb6080000` | established |
| Two-wire bus | `0x1f330000` | `0xbf330000` | established |
| Timer block | `0x1f340000` | `0xbf340000` | established |

## Channel registers

All channel registers are 64-bit, big-endian doublewords. The first five are common to input and output.

| Offset | Input | Output |
|---:|---|---|
| `+0x00` | control | control |
| `+0x08` | status, read-only | status, read-only |
| `+0x10` | configuration | configuration |
| `+0x18` | next descriptor | next descriptor |
| `+0x20` | field offset | field offset |
| `+0x28` | line width | field size |
| `+0x30` | horizontal clip, odd | horizontal padding, odd |
| `+0x38` | vertical clip, odd | vertical padding, odd |
| `+0x40` | alpha, odd | horizontal padding, even |
| `+0x48` | horizontal clip, even | vertical padding, even |
| `+0x50` | vertical clip, even | genlock delay |
| `+0x58` | alpha, even | hardware configuration (`VHW_CFG`, shared by the chip) |
| `+0x80` to `+0xb8` | 32 descriptor entries, 16 bits each | same |

The fields, established from the IRIX source (the driver's own values confirm the ones it writes):

| Register | Fields, by bit |
|---|---|
| control | 0 DMA enable; interrupt enables: 1 vertical sync, 2 DMA complete, 3 lost sync or genlock, 4 buffer field overflow, 5 horizontal overflow, 6 vertical overflow, 7 FIFO, 8 CRIME memory error, 9 general-purpose input |
| status | 0 DMA active; 1 to 9 the causes in the control order; 10 input sync present |
| input configuration | 0 channel reset release, 1 D1 reset release, 3:2 source (AB, CD, loopback from port E, from port F), 4 precision, 5 error correction, 9:6 start-of-field count, 12:10 format, 13 dither, 15:14 memory mode (linear, tiled, mipmap 512x128, mipmap 512x256), 16 interleaved |
| output configuration | 0 channel reset release, 2:1 port E source and 4:3 port F source (off, pass-through, YUV, alpha), 5 genlock reset release, 7:6 genlock source (internal, external, port AB, port CD), 8 precision, 9 error correction, 13:10 and 25:22 odd and even start-of-field counts, 16:14 format, 17 notch filter, 19:18 clamping, 20 interleaved, 21 memory mode (linear, tiled) |
| next descriptor | 31:6 table address, 2 valid, 1:0 input field (0 any, 2 odd, 3 even); on output bit 0 picks odd (0) or even (1) |
| field offset, line width, alpha, genlock delay | 15:0; 11:0 bytes; 7:0; 10:0 clocks |
| field size | 21:12 lines, 11:0 bytes per line |
| horizontal clip | 9:0 start, 19:10 end, 29:20 filter count, 37:30 scale ratio, 38 scaling on, 40:39 filter (none, PAL, NTSC, half) |
| vertical clip | 9:0 start, 19:10 black-fill end, 29:20 end, 37:30 scale ratio, 38 scaling on |
| horizontal padding | 9:0 end-of-active to start-of-active, 19:10 to end of line, 29:20 to image, 39:30 filter count, 41:40 filter |
| vertical padding | from start of field: 9:0 end of blanking, 19:10 start of blanking, 29:20 end of field, 39:30 start of image |
| `VHW_CFG` | 0 and 2 reset release for ports AB and CD; 1 and 3 port select (AB: analog or primary D1; CD: camera or secondary D1); 4 audio sync reset, 6:5 source, 7 precision, 8 correction; 9 GBE framelock reset, 11:10 source, 12 precision, 13 correction, 17:14 and 22:19 odd and even counts; 18 general-purpose output; 35:32 chip revision |

Pixel format codes are 0 RGBA32, 1 16-bit 1555, 2 YUV 4:2:2 8-bit, 3 the same at 10 bits, 4 ABGR32 (established, IRIX source) and 5 YUVA 4:2:2:4 (established, the video library's packing table).

## Two-wire bus

The MACE two-wire bus programs the video-port chips; the audio driver reaches the same bus. Accesses are 64-bit.

| Offset | Register | Fields (established, IRIX source) |
|---:|---|---|
| `+0x00` | configuration | 0 reset, 1 fast mode, 2 data override, 3 clock override, 4 data line in, 5 clock line in |
| `+0x10` | control and status | 0 force idle (write 0) and not idle (read), 1 direction (1 reads), 2 hold the bus after the byte, 4 transfer busy, 5 no acknowledge, 7 bus error |
| `+0x18` | data | 7:0 |

The driver changes only the low four configuration bits (`mvpi2c_config`, `0x856c`). Reset is a write of 1, followed by 2 for fast mode or 0 for standard (`0x8690`, `0x8704`), established.

The IRIX PROM source and the driver transfer alike (established):

- Take the bus: if status bit 0 is clear, write the control word; otherwise write it with bit 0 clear, poll until bit 0 reads 0 (200 tries), and fail if bit 7 is set.
- Write a register: take the bus with `0x4` (hold, send); send the chip address, then the register number; write `0x1` (last byte); send the value. A burst keeps the hold until the last byte.
- Read by register number: take the bus with `0x5`; send the address; write `0x1`; send the register number; take the bus with `0x5`; send the address with bit 0 set; write `0x3`; wait for bit 4 to clear; read data; write `0x0`.
- After each byte, wait for bit 4 to clear, then for bit 5 to read 0 (200 polls each). A timeout or bit 7 fails the transfer; the chip is then treated as absent by the probe.

The PROM probes `0x88` (video encoder, by its current register) and `0x48` (video decoder, registers `0x00` to `0x1f`). The other chips the driver probes are on [the media modules page](https://github.com/jamesbraid/chips/blob/main/platforms/ip32/media-modules.md).

## Timer snapshots

The timer block holds the universal time counter at `+0x00` and one 64-bit snapshot per video channel at `+0x38` (input 1), `+0x40` (input 2) and `+0x48` (output), established. The driver's timestamp routine (`0x1884`) reads the channel's doubleword at base `+0x38` plus 8 times the channel number. It takes the high word as the media stream counter (MSC), extending it with a wrap counter it keeps in memory, and passes the low word through `fill_ust_highbits` and `ust_to_nano` as the time (UST). For channel 3, the screen capture path, it asks CRIME instead and falls back to the `+0x00` counter.

So the software expects MSC in bits 63:32 and UST in bits 31:0 (established). The source header declares the same split, although its comment says a 64-bit read at the pair returns UST high, and the MACE 2.0 specification (PDF pages 56 and 148) puts UST high. That the silicon returns MSC high is inferred. MSC bit 0 is the field ID (0 odd) and the bits above it count frames (inferred, PDF page 56).

## GBE capture block

Nine 32-bit words at GBE `+0x80000` to `+0x80020`, `VC_0` to `VC_8`. Fields are established from the IRIX source.

- `VC_0` and `VC_1`: left in 11:0 and right in 23:12, then top and bottom. The driver copies them from the capture path's control record (`mvpreg_syncpath_controls`, `0xbe74`).
- `VC_2`: 0 DMA enable, 1 flicker filter, 2 automatic field advance, 3 full screen, 4 colour-space bypass. The start routine sets bit 0 once, after `VC_3` (`0x7fc`).
- `VC_3`: 0 field, 1 descriptor-list DMA, 2 field corrupt, 3 end of field, 4 odd or even, 31:5 descriptor address.
- `VC_4` to `VC_8`: ten 16-bit tile numbers, two per word. The driver copies them from a descriptor block itself (`0x7bc` to `0x7e0`); the specification says the descriptor-list DMA does not work on GBE 1.1 (inferred).

`mvptransfer_stop_dma` zeroes `VC_0` to `VC_3` when a screen capture path stops (`0x87c`), and `mvpreg_initmace` zeroes all nine.

## Bring-up

The shipped PROM calls its A/V setup once at boot (established, [PROM page](https://github.com/jamesbraid/chips/blob/main/software/firmware/ip32/prom-firmware-video-i2c.md)). It touches nothing unless `videotiming`, `videoinput`, `videooutput` and `videogenlock` are all set to known values; on the factory environment it only sets `videostatus` to `illegal_env_var`. When they are set it probes the two chips (`av_error` if one is absent), writes control and configuration to 0 on each channel, loads the clip or padding words, field size or line width, offset, configuration, genlock delay 1 and `VHW_CFG` `0x800005` for inputs 1 and 2 and then the output (ORing `videoinput` into the input configuration and `videooutput` and `videogenlock` into the output one), writes the chip register tables and sets `videostatus` to `inited` (established, IRIX source; the constants match the shipped image).

The kernel skips its own defaults when `videostatus` is `inited` or `initialized` (`mvpavio_preset_status`, `0x5e30`). Otherwise `mvpreg_init` runs `mvpreg_initmace` for input 1, input 2, the output and the capture block, and in every case ends with `mvpreg_setpassthru`. `mvpprobe` (`0x7348`) reads the revision from `VHW_CFG` bits 35:32.

The kernel writes (`mvpreg_initmace`, `0xb6a8`): input line width `0xb40`, both alphas `0xff`, configuration `0x100e3` (525 lines) or `0x100a3` (625), output field size `0xf3b40` or `0x120b40`, output configuration `0x980e35` or `0x980a35` and genlock delay `0x5e2` or `0x5ef`. It stores each configuration word with its enable bits in one write.

## Interrupts

The three channels raise CRIME interrupts 0 (input 1), 1 (input 2) and 2 (output), established (IRIX source). The driver sets enables only through `mvptransfer_enablechannel` (`0x17d8`), and its arguments across `mvp.o` are only these (established):

- 2, vertical sync alone (`0x2b9c`, `0x3de0`, `0x40b4`);
- 3, DMA and vertical sync (`0x2384`, `0x2af4`);
- 7, DMA, vertical sync and DMA complete (`0x35dc`).

No error cause or the general-purpose input is ever enabled. The interrupt handler reads status once on entry, which clears the causes, and tests the error bits it finds there. `mvpinterrupt_clear` (`0x95c4`) reads status, discards it and clears the nine low control bits. Status read-to-clear, with DMA active and sync present reflecting live state, is inferred (PDF page 36).

## DMA and descriptors

The next-descriptor register takes the physical address of a 64-byte table ORed with a flag byte, zero-extended (`mvptransfer_start_dma`, `0x524`, store at `0x70c`). The flag is valid plus field: 6 odd and 7 even for interleaved capture, 4 for either field (`0x3968` to `0x3aa0`), established. The table holds 32 entries, each bits 31:16 of a 64 KiB page or tile (established, IRIX source). The hardware clears the valid bit after copying the table, a zero entry ends a linear field with the buffer overflow cause, and next descriptor, field offset and line width or field size take effect at the next field (inferred, PDF pages 28 to 56).

For interleaved capture the driver queues one buffer twice, once per field, and reads MSC bit 0 to decide which. The sequence and the recovery branches are on [the capture page](https://github.com/jamesbraid/chips/blob/main/devices/mace_video_in/irix-capture.md#the-second-field-of-an-interleaved-capture).

## Byte order

Registers are big-endian doublewords, and `VC_0` to `VC_8` are 32-bit words. Pixel memory is big-endian only; 10-bit components sit left-aligned in 16 bits (inferred, PDF pages 27 to 40).

## Errors

The MACE 2.0 specification (PDF page 35) stops a channel on FIFO overflow or underflow, ends a field on a zero linear descriptor and raises cause 8 on a CRIME memory error (inferred). On the software side (established): an input vertical sync without DMA complete is counted as an error (`mvptransfer_too_many_errors`, `0x34`), and output recovery clears control bit 0, rewrites the next descriptor and enables again (`mvptransfer_fix_output`, `0x21cc`; `mvptransfer_cleardma`, `0x226c`).

## Timing and ordering

- Every register read in the driver goes through `pciio_pio_read64`, which raises the interrupt level and waits 5 us on each side of the load (`0xc9b4`), established.
- The descriptor, field offset and line width are double-buffered at the field, and DMA complete means the data is in memory (inferred).
- Clip and padding words have odd and even copies so software can change the one not in use (inferred, PDF pages 45 to 51). The kernel copies the library's words unchanged (`mvpreg_syncpath_controls`), established.
- When a genlock field changes, `mvpreg_syncdevice_controls` writes the output configuration with genlock reset held and then released (`0xc850`, `0xc868`), established. The genlock delay must be nonzero with a genlock source (inferred, PDF page 53); the driver does not check it.
- When a setup changes the input clip, `mvpreg_syncpath_controls` may first store the configuration with both enables clear (`0xc480`); otherwise it stores the word whole (`0xc1e8`), established.

## Filters, formats and arithmetic

The chip clips, converts square and non-square pixels, scales down and builds mipmaps on input, and notch filters, converts, clamps and pads on output. The colour equations, filter ratios, mipmap layouts and the library's clip, filter count and scale ratio words are on [the video page](https://github.com/jamesbraid/chips/blob/main/devices/mace_video_out/mace-video.md#filtering-and-conversion) and [the capture page](https://github.com/jamesbraid/chips/blob/main/devices/mace_video_in/irix-capture.md#scalers-and-filters-on-by-default).

## Revisions and driver workarounds

`hinv` prints `MVP unit 0 version 1.N`; the 1 is the `VHW_CFG` revision on published machines (inferred). The video library scales its clip width for square-pixel capture by 1.1 (525) or 0.91666668 (625) on revision 1, and by 1.125 or 0.9375 on revision 0, and `MVP_USEREV` overrides the revision (established, [capture page](https://github.com/jamesbraid/chips/blob/main/devices/mace_video_in/irix-capture.md#horizontal-clip-filter-count-and-line-width)). The 5 us waits around every read and the hand copy of the GBE tile list are the other workarounds seen. No erratum document is held.

## Software expectations

- IRIX: the sections above. User programs reach the hardware only through the driver's ioctls.
- PROM: A/V setup as under bring-up.
- Linux, NetBSD and OpenBSD have no MACE video driver.
- The GBE framelock start-of-field counts in `VHW_CFG` are 2 for the even field and, for the odd field, 3 unless bit 0 of one byte of the driver's settings record is set, then 2 (`0xc6f4`, `mvpreg_gettiming` `0xc564`). The byte is picked by genlock source. The probe stores a sensed timing code in one of these bytes (`0x5268`), and odd codes are the 625-line timings, so the count is 3 at 525 lines and 2 at 625 (inferred; it matches the library's timing table).

## Board wiring

Ports AB (analog decoder or primary D1) and CD (camera or secondary D1) are selected by `VHW_CFG` (established, IRIX source). Port E also drives the analog encoder (inferred, PDF page 17). One two-wire bus reaches the module chips. The three interrupts go to CRIME 0 to 2.

## Unknown

Each needs the hardware, or a later specification.

- The word order of the timer pair on the silicon, and whether MSC bit 0 names the field starting or ending: one 64-bit read of a running pair on an O2.
- Reset values other than control and status (which the specification puts at 0): a read before the first write after power-on.
- Whether the part accepts an enable bit stored with other changed configuration fields, as PROM and kernel do, or ignores some of them: a read-back on an O2.
- Narrow, unaligned and undefined-slot accesses: a physical access.
- FIFO depth, what a memory error leaves behind and the recovery the part needs: induced errors on an O2.
- Filter taps and phase, the weighting of a partial last line, 1555 widening and narrowing, the YUVA alpha byte, chroma at line ends and a line width that differs from the delivered bytes: captured fields with known input.
- Which field leads a frame and whether the O2Cam alternates parity: a capture of a known source.
- On the two-wire bus, repeated START, the real clock rates and a data write with the direction set to read: a bus analyser.
- The camera button's polarity and net to the general-purpose input: the board schematic.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Channel registers](#channel-registers) |
| reset values | Unknown: all but [control and status](#unknown); would be settled by a read before the first write |
| bring-up sequence | [Bring-up](#bring-up) |
| interrupts | [Interrupts](#interrupts) |
| DMA and descriptor formats | [DMA and descriptors](#dma-and-descriptors) |
| byte order | [Byte order](#byte-order) |
| error behaviour | [Errors](#errors) |
| timing and ordering | [Timing and ordering](#timing-and-ordering) |
| revision differences | [Revisions and driver workarounds](#revisions-and-driver-workarounds) |
| software expectations | [Software expectations](#software-expectations) |
| pixel formats and arithmetic | [Filters, formats and arithmetic](#filters-formats-and-arithmetic) |
| algorithms | [Filters, formats and arithmetic](#filters-formats-and-arithmetic) |
| errata and driver workarounds | [Revisions and driver workarounds](#revisions-and-driver-workarounds) |
| board wiring | [Board wiring](#board-wiring) |

Checklist: complete

## Cold read

Last read at 4f6009982322 on 2026-12-28: 9 gaps fixed, 9 hardware-only, 12 model approximations listed below.

Read against the QEMU `sgi-origami` branch at d9d70dba130c (`hw/mips/sgi/mace-video.c` and the MACE manual page). The hardware-only gaps are the nine under [Unknown](#unknown).

- Registers other than control and status reset to zero.
- A field moves in one step when the raster passes its last image line; there is no FIFO, so overflow and underflow are never raised.
- Clip and padding words are taken at start of field.
- Both resize filters interpolate between two samples with the ends repeated; the scaler divides a partial line by the weights it has and rounds.
- Capture to 1555 takes the top bits without dither, and playback repeats them.
- Chroma is repeated at the line ends, and 10-bit samples are carried as 8.
- A 32-bit access to a timer pair takes the big-endian half.
- Other widths and empty slots log, read zero and drop writes.
- A tiled field offset loses its low nine bits, and a tile missing from the table is a buffer overflow.
- A host signal puts the top line in the odd field and ignores the start-of-field count.
- Audio sync, GBE framelock and the general-purpose pins are not modelled.
- The module chips store their registers and change nothing; the interface chip is absent.

# O2 CRIME: identity, interrupts, renderer interface and pixel pipeline

CRIME is the O2's memory controller, interrupt controller and rendering engine. The IRIX kernel, the OpenGL library and the X server write its registers in a fixed order, and this page records what they write, in that order.

Also called: CRIME (CPU, Rendering, Interconnect and Memory Engine, the O2 board's IP32 system ASIC), Petty Crime (the first revision), CRIME 1.1 and 1.5, CRM (the name `gfxinfo` and the graphics library use), `crime.a` and `crime.o` (the IRIX graphics driver), the RE (rendering engine) and the MTE (memory transfer engine).

This is the IRIX side. What the hardware is, register by register, is in the crime repository's pages for [CRIME](https://github.com/jamesbraid/crime/blob/main/devices/crime/README.md), the [rendering engine](https://github.com/jamesbraid/crime/blob/main/devices/re/README.md) and the [transfer engine](https://github.com/jamesbraid/crime/blob/main/devices/mte/README.md). The constants the kernel and library apply are listed with their grades in [kernel register use](../kernel/hardware-register-use.md#o2-crime), and the kernel's pixel-DMA request constants in [formats/crime_dma/format.toml](../../formats/crime_dma/format.toml).

Labels follow [AGENTS.md](../../AGENTS.md): established, inferred, unknown. Kernel facts were checked against the objects of the IRIX 6.5.30 IP32 boot set (`crime.a` and `kernel.o`); library and X server facts are the crime repository's readings of `libGLcore.so` and `crm.so`, except where an address is given here. Published sources are graded inferred unless a shipped binary confirms them. They are the CRIME 1.5 specification (revision 0.3, 2 June 1997, page numbers from the PDF), the GBE ASIC specification revision 1.1 (18 July 1996), and the public NetBSD sgimips and Linux IP32 drivers.

## Sources

The binaries are the graphics objects of the IRIX 6.5.30 overlay disc `Instalation_Tools_and_Overlays1.image` (SHA-256 `0e8b0610955686f3be551b73f17b80c6748ed7e6ff8898dd66766898b4c8222b`):

| Object | Bytes | SHA-256 |
|---|---:|---|
| Graphics kernel archive | 228,420 | `bbea587ce476a475461f8d0147d651ffc4aec7d39e6da61d33435dc9650e182a` |
| Renderer context object | 61,572 | `1cc4da3459d921fe6c82feac5064ec8db4264902c9910fb309e75b2cc72afd07` |
| Renderer initialisation object | 19,972 | `8a1446b8d97db07547eeff22bbc7d72ed1daa98fed1c828ffc3db640f1c82d97` |
| Tile allocation object | 26,388 | `f422bfb8e7ac546418a30f9a676ffb3d52874cf1615d223601c3c685cc48e621` |
| Pixel-transfer object | 11,268 | `f66d63177831f79cacf818b98688cf07a69f7dec4ba26e70abd41cc487812423` |
| Retrace object | 32,916 | `1839b4af7754b7d853eccbcf9f3ca5531219f01ea5fe382b399b7b3d5f41190e` |
| Machine-dependent kernel object | 504,132 | `ebf09eeae80f3726d7b324e2d829983adee15f79af215d256b6d33ed24cef3b6` |
| OpenGL core library, N32 | 2,572,500 | `b33ef449a0ffa93afd9242bc331eeb81111e22e81e3d8b7f1b6045c666cc9492` |
| X server display module | 1,861,396 | `4d5bf5d105b6afbb94300385daebf2b72b84f4454190fc081652131c92615b7a` |
| X server executable | 3,120,928 | `68792b0377bde4be868d03618c34b0dbaa7696cb8b1b5fd9cf40bb09ebbc7166` |
| Video-control client library, N32 | 76,084 | `9feef3be85dbeac2e1cad3e4a150cbb455938179c7f9ed9f72ce1e800cf4c47f` |
| Base kernel archive (tile allocator member) | 2,860,500 | `9bd72a24c18d8ebc219a37594db140eb1cf7952a1cae9d79745b9db8ed3649f4` |

The renderer context, initialisation, tile, pixel-transfer and retrace objects are members of the graphics kernel archive. The video-control library has not been re-read.

The binaries show what the software expects the hardware to do. They do not prove the silicon. Where a fact here is only inferred, the text says so.

## Identity and address windows

- **Identity** (established): the graphics probe reads the low byte of the CRIME block and accepts the part only when bits 7:4 are `0xA` and the byte is not `0xa0`. A part reporting the 1.5 specification's value `0xb1` (PDF page 114) is refused, so IRIX 6.5.30 does not start graphics on it. Checked: `crimeProbe` in `crime_init.o` at `0x44` loads the doubleword at `0xb4000000`, masks the low byte, requires `0xa0` in the top nibble and returns 0 when the byte equals `0xa0`.
- **Board revision letter** (established): the kernel's board information routine (`crimeInitInfo` in `crime_init.o`) also reads the renderer's interface-buffer control word at `+0x400`, before any write of it, and adds bit 0 to the ID revision to form the letter `gfxinfo` prints. The PROM uses the same bit to pick a monitor timing and to name the graphics. All 56 captured `gfxinfo` runs print revision C, so bit 0 reads 1 on those boards at that moment (inferred; a model returning 0 gets revision B).
- Inferred: shipping O2s report family `0xA`. This is the reading the accepted family implies, not a measured value. The specification's note on PDF page 114 says Petty Crime and CRIME 1.1 reported ID `0xA`, with revision numbers 0 and 1.
- **Address windows** (inferred, from the specification's map; Table 3-1 on PDF page 48 and the text on page 47, checked against the document): low memory alias at 0, frame and depth apertures at `0x10000000` and `0x12000000` (32 MiB each), CRIME at `0x14000000`, GBE at `0x16000000`, MACE from `0x18000000` to `0x1fffffff`, a high alias at `0x20000000` (512 MiB; the table marks its responder with a question mark), full memory at `0x40000000` (1 GiB), and a no-ECC alias at `0x80000000` (1 GiB). The decode is 40-bit. A location should be reached through only one of the low, high or full aliases.
- Established: no IRIX graphics object builds an address in either aperture. Inferred: IRIX renders and scans out only through the TLBs and tile lists.
- **GBE tile addresses**: the specification lists only `0x40000000` to `0x7fffffff` as GBE-visible memory (PDF page 49). The IRIX GBE tile lists hold 13-bit tile numbers, and the Linux driver builds `phys >> 16` of low memory (established on both sides). Inferred: GBE and the engine read a tile number as a memory offset, so the number names the same RAM whichever window the CPU used.

## Error and interrupt inputs

- **Inputs** (established): IRIX registers 4 or 5 (MACE ISA), 16 (retrace), 17 (pre-blank), 18 and 19 (further GBE lines, unused), 20 and 21 (bus errors), 25 (renderer FIFO at or below empty), 26 (renderer FIFO above full), and 28 and 29 at priorities 1 and 2. IRIX does not use 22 to 24 or 27. Checked: `crime_init` (`crime.o`, `0x5364`) installs `crimeRetraceHandler` on 16, `crimePreblankHandler` on 17, `crimeFifoEmptyHandler` on 25 and `crimeFifoFullHandler` on 26. `crimeInterrupt` (`crime.o`, `0x4af8`) serves 18 and 19. `mlreset` (`kernel.o`, `0x8738`) installs `synthclock` on 28 and `synthackkgclock` on 29 at priorities 1 and 2, `buserror_intr` on 20 and 21 at priority 3, and a power-switch handler on MACE ISA input 5. Input 4 was not found in these objects.
- Inferred: 28 and 29 are the software inputs, raised through the software-interrupt word. The NetBSD names are SOFT0 and SOFT1. The dispatcher sets them from two kernel flags. Their handlers are named `synthclock` and `synthackkgclock` in the kernel's symbol table, so they most likely carry a synthesised clock tick, but nothing read shows what the tick drives.
- **Bus-error inputs** (established): one handler is installed on both inputs 20 and 21 at the same priority. Which input the silicon raises for CPU errors and which for memory errors is **inferred**: CPU on 20 and memory on 21. NetBSD (`crimereg.h`: `CRIME_INT_CRMERR` is bit 20, `CRIME_INT_MEMERR` bit 21) and Linux (`ip32_ints.h` numbers `CRIME_CPUERR_IRQ` 20 and `CRIME_MEMERR_IRQ` 21) agree, and so does the specification's own interrupt register table, whose revision notes (PDF page 233) say the VHDL, the specification and the software defines all place the memory error at 21 and the CPU interface error at 20. Only the prose of section 5.7.2.2 (PDF page 109) says CPU on 21. Whether the silicon matches the table is not settled by a measurement, hence inferred.
- **Capture** (established): the handler reads the CPU error words at `0x40`, `0x48`, `0x58`, and the memory error words at `0x250`, `0x258`, `0x260` and `0x268`. It clears `0x48` and `0x250` by writing zero. It never reads `0x4048`, which the 1.5 draft uses.
- **Decoders** (established, decoder selection; inferred revision mapping): the kernel caches a revision code from the identity. The code is 17 when the low nibble is non-zero, then 19 or 20 from the upper word, and 0 otherwise. Zero selects the revision 0 decoder and any other value the revision 1 decoder. Inferred: 17, 19 and 20 are revisions 1.1, 1.3 and 1.4.
- **Acknowledgement** (established): the retrace and pre-blank handlers clear bit 16 or 17 of the edge word at `0x28` with a read-modify-write.
- **Entry and dispatch** (established): the interrupt entry path saves the mask word at `0x18` and installs a per-priority mask, restoring it on exit. `VEC_int` (`kernel.o`, `0x0`) ORs the priority level it came from into bits 63:32 of the mask it read and saves that doubleword in the exception frame, so a later write of the saved word carries a level in the upper half. Nothing reads those bits back from the register (inferred: the masks are 32 bits, and the level used on exit comes from a CPU register). Enable and disable edit software mask tables only. The dispatcher reads the status word at `0x10`, ANDs it with the saved mask (low 32 bits), and loops until nothing is pending.
- **Absent interrupts** (established): IRIX uses no MTE-done or engine-idle interrupt, only the buffer empty and full levels. Linux names idle interrupts at 24 and 27. Whether either covers the MTE is unknown.
- Inferred from the GBE rev 1.1 specification: four line-match interrupts latch in CRIME, and only software clears them there.

## Control, time and memory words

- **CONTROL `0x08`** (established offset and early-reset writes; bit names from the NetBSD driver, which names bit 12 `CRIME_SYSADC` and bit 13 `TRITON_SYSADC`, inferred): bits 13 and 12 are the SysAD bits, 11 hard reset, 10 soft reset, 9 watchdog enable, 8 big-endian, 7:4 and 3:0 queue high-water marks. Early reset clears bit 9 on every CPU. Bits 13:12 are cleared on R10000-family CPUs and set on the others, which the source states as implementation `0x23` and later. Checked: `mlreset` (`kernel.o`, `0x8738`) reads the doubleword at `0xb4000008`, clears bits 13, 12 and 9 when the processor implementation field is below `0x23`, and otherwise clears bit 9 and sets bits 13 and 12. The specification (PDF page 114) calls bit 13 the R5000 SysADC parity-generation control and bit 12 the CRIME SysADC check control, and marks both not used in CRIME 1.5. The electrical meaning of the SysAD bits is **unknown**.
- **Watchdog `0x30`** (established): written zero at start-up and never armed. Checked: `mlreset` stores zero at `0xb4000030`. The specification names `0x30` the watchdog timer and `0x38` the CRIME timer (PDF page 113).
- **Time `0x38`** (established): a free-running counter. IRIX reads its low word and states a resolution of 15000. The unit is inferred to be picoseconds, a 66.67 MHz tick.
- **Memory control `0x200`** (established): 1 enables and 0 disables. It is ECC checking: `ecc_enable` (`kernel.o`, `0x9254`) writes 1 once memory has been initialised for ECC and checking is on, and `ecc_disable` (`0x9268`) writes 0. The kernel never touches the bank registers or the refresh counter. The PROM sets them.
- **Interrupt mask `0x18` and status `0x10`**: see above.
- The word at `0x270` is named ECC replacement check bits in the specification's memory-control register list (inferred); no IRIX code read here uses it. How the kernel decodes the CPU and memory error status bits is in [the error register page](https://github.com/jamesbraid/crime/blob/main/devices/crime/errors.md).

## Renderer interface buffer and flow control

- **Control word `0x400`** (established layout as the kernel writes it): `count | stall << 7 | empty << 14 | full << 21`, four 7-bit fields. The first write is `0x0fefff0a`: full 127, empty 63, stall 126, count 10. Then, per CPU, R10000-family and RM7000 modules get full 20, empty 0, stall 19; other R5000-class modules get full 48, empty 24, stall 47. The count stays 10. Checked: `crimeInitHW` (`crime_init.o`, `0xb90`) builds exactly these words and writes them to `0x400`. It picks full 20 (the kernel variables `r10kfifohigh` and `r7kfifohigh` both hold 20) for implementation below `0x23` and for `0x27`, and full 48 and empty 24 for the rest. The interrupt handlers later rewrite only the empty field (bits 20:14) or the full field (bits 27:21). Inferred: the fields drive the interrupts at the levels the specification's prose describes (PDF page 185).
- **Status `0x4000`** (established): occupancy in bits 24:18, masked with `0x7f`, and idle in bit 28. The context-save routine reads a start pointer in bits 5:0 and a write pointer in bits 11:6.
- **Depth**: inferred 64 entries, strongly. The full-level handler reports overflow at an occupancy of 65 or more, the context-save routine walks the buffer as a ring of 64, and `mte_fifo_wait` counts free slots as 64 minus the level. The specification prints 128-entry arrays (PDF page 163). See the conflicts table.
- **Flow control** (established): the library never reads occupancy. It writes without checks and relies on the hardware stall and on input 26. On input 26 the kernel raises the full threshold to the current level plus one, enables input 25 and deschedules the writer. Input 25 restores the thresholds and wakes the writer. The library's only status reads poll the idle bit after a zero write to the pixel-pipeline flush at `0x21f8`.
- **Flush word `0x4008`** (established): only the kernel writes it, always with zero. It is written after TLB loads, between batches of initialisation TLB writes (each batch preceded by a full drain), on context switch and clip validation, and at the end of context save. Context save drains committed work, copies each entry from the start pointer up to the write pointer (address array as 64-bit, data array as two 32-bit reads), then writes `0x4008`. Inferred: the write does not discard writes already made, since many of the kernel's stores of it follow table loads that must take effect; it most likely moves the start pointer to the write pointer ([interface buffer](https://github.com/jamesbraid/crime/blob/main/devices/re/interface-buffer.md#the-register-at-0x4008)). The hardware's own effect on the pointers is **unknown**; no shipped code depends on it.
- **Engine reset `0x408`** (established write; role inferred; initialisation also writes it: checked in `crimeInitHW` at `0xbe4`): after a drain, idle or empty-wait timeout, the kernel writes zero to `0x408`, waits 10 microseconds and rewrites the interface-buffer control word. It does not reload TLBs or shadows. The other writers are `crimeInitHW` and the early start-up routine `crime_earlyinit` (`crime.o`, `0x5204`; `crimeError` is at `0x57d4`), plus the `ide` diagnostics. Nothing reads it. Inferred: the write resets the engine and its interface buffer, returning the control word to its power-on value. The specification's table ends at `0x400`.
- **Address word of an interface-buffer entry** (established software decoding): register index in bits 39:32, group in bits 42:40, lane code in bits 44:43, and bit 45 as a stop marker. See `IB_ADDR` in the reference.
- **Commit** (established): the final write of each primitive goes through the `0x800` START alias of whichever register is written last, not a fixed one. Global registers are written twice, to the hardware and to a kernel-provided shadow page. Per-primitive registers are written only to the hardware.

## TLBs

| TLB | Registers | Entry | Value the kernel loads |
|---|---|---|---|
| Frame buffer A, B, C | 64 each | 16-bit, four per register, first in bits 63:48 | allocator frame >> 4 |
| Texture | 28 | 16-bit, four per register | tile number, with bit 15 set |
| CID | 4 | 16-bit, four per register | tile-list entry, unchanged |
| Linear A, B | 16 each | 32-bit, two per register | page frame, with bit 31 set |

- **Frame-buffer TLBs** (established from the kernel loader): tile column x, row y uses register `y * 4 + x / 4`, and the halfword at byte offset `2 * (x & 3)` of the big-endian doubleword. An entry v maps page frames `v << 4` through `(v << 4) + 15`. The graphics driver adds no flag of its own; bit 15 is already in the frame number (below). Sixty-four registers give a 16 by 16 tile grid, the 2048-pixel limit (PDF page 186).
- **Bit 15 of a tile entry** (established for the software): the base kernel's tile allocator ORs `0x80000`, the no-ECC alias (PDF pages 47 to 48), into the frames of tiles allocated for the frame buffer, so bit 15 of their entries is set; texture and imported video entries get `0x8000` ORed in explicitly, and the `ide` diagnostics set it on every entry over low memory. Inferred: the engine treats bit 15 as a valid bit and drops an access through an entry without it (specification PDF 137 and 49; [validity and misses](https://github.com/jamesbraid/crime/blob/main/devices/re/memory.md#validity-and-misses)). Every tile the graphics driver allocates is zeroed first.
- **Linear TLBs** (established): two 32-bit entries per register. The even page sits in bits 63:32, and the entry is the page frame ORed with `0x80000000`. The register index is `(page >> 1) & 15`, and each TLB covers 32 pages of 4 KiB. Inferred: the page value is a 4 KiB frame number.
- **Pinned buffers** (established): a user buffer of at most 32 pages is loaded by graphics ioctl `0x5605` with `{address, length, flags}`. Flag 4 selects linear A, otherwise B, flag 8 marks hardware read-only access, and flag `0x40` commits a null pixel-pipeline write and waits for idle before unlocking. A failure or a zero length clears all 16 registers and writes `0x4008`. Flag bit 5 is passed through to both loaders and neither tests it, so it has no effect (established over both loaders).
- **Texture TLB** (established): the kernel keeps a 28-register image per texture and writes all 28 doublewords on each bind.

## Pixel pipeline encodings

All of these are established from the OpenGL library's register setters, unless marked otherwise.

- **DrawMode `0x2018`**: logic-op enable is bit 9, dither is bit 8, hardware fog is bit 14 and the antialiasing stage is bit 12. This matches NetBSD and reverses the specification's table (PDF page 174). See the conflicts table.
- **Primitive `0x2060`**: triangles are `0x02000000 | edge << 16`. The depth clear is the rectangle `0x03020000`.
- **Vertex words**: triangles send biased binary32 words `0x48040000 + 64x`. The depth clear sends `0x00840000 + 64x` from the same bias, `0x21000` (established). The two agree only in bits 18:0. The rasteriser reads at most those bits, an unsigned 13.6 field, with bit 18 meaning +4096 (inferred). No capture shows which upper bits the silicon ignores.
- **Colour**: `Shade.fgColor` packs 8-bit R, G, B and A in bits 31:24 down to 7:0. Smooth-shading starts and slopes are 0 to 255 colour values times 4096, truncated toward zero, a 9.12 value. The 12-bit colour-index visual uses 256 in place of 255.
- **Depth**: window z spans 0 to `0x3fffffff`. Zs, dz/dx and dz/dy are 64-bit truncations of window z times 64, so a 24-bit buffer value carries 12 fraction bits. That fits the specification's 25.12 format (inferred). `Depth.func` at `0x21c0` holds the GL function minus GL_NEVER in bits 27:25, bit 24 on the stencil-only path (meaning **unknown**), and the clear depth in bits 23:0, computed as `0x3fffffff * clear >> 6`.
- **Stencil mode `0x21e0`** (the specification's table is empty, PDF page 182): reference in 31:24, value mask in 23:16, function in 14:12 (GL function minus GL_NEVER), stencil-fail operation in 11:8, depth-fail in 7:4 and depth-pass in 3:0. Operations: KEEP 0, ZERO 1, REPLACE 2, INCR 3, DECR 4, INVERT 5. The stencil write mask is at `0x21e8`.
- **LogicOp `0x21b0`** (table empty, PDF page 182): GL op minus GL_CLEAR, all 16 values.
- **Alpha test `0x2198`** and **blend function `0x21a8`** match PDF pages 180 to 181. When the drawable has no alpha, DST_ALPHA is sent as ONE, ONE_MINUS_DST_ALPHA and SRC_ALPHA_SATURATE as ZERO.
- **Texture mode `0x2110`**: the minification and magnification codes match PDF page 178. The wrap codes match too, except for the border clamp: the specification (PDF page 179) has CLAMP 0, REPEAT 1, CLAMP_TO_EDGE 2 and CLAMP_TO_BORDER 3, and IRIX sends REPEAT as 1, CLAMP as 0 and CLAMP_TO_EDGE as 2. CLAMP_TO_BORDER is sent as **1** with the border colour loaded. A library-wide override sends CLAMP and CLAMP_TO_BORDER as 2. Code 3, the specification's border clamp, is never written. Environment functions are MODULATE 0, DECAL 1, BLEND 2 (which loads the environment colour) and REPLACE 3. Map level bits 17:14 hold `10 - (level field)`, and bits 13:10 hold the maximum level. Bit 24 selects subtiled texels, and bits 23:20 and 19:18 hold the type code and log2 bytes per texel.
- **Texture format `0x2118`** (64-bit, see the reference): the coordinate scale puts a texture coordinate of 1.0 at 2^14 after the perspective divide, leaving 4 sub-texel fraction bits and a 1024-texel maximum (inferred).
- **Filter arithmetic** is **unknown**. No library code computes weights for the hardware path. A capture of a magnified two-texel texture would settle the weight precision and rounding.
- **Fog** (established): `Fog.color` at `0x2170` holds three 8-bit components in bits 31:8. The fog steppers at `0x2178`, `0x2180` and `0x2188` are 32-bit integers, the vertex fog factor (0 to 1) times 255 times 4096. The specification (PDF page 169) calls the format a 9.12 two's-complement value, which holds that range. Point gradients are zero, and triangles solve the same plane equation as the colour steppers. Unknown: the hardware blend formula and whether the stepper clamps.
- **Antialiased lines** (established): `__glCrmAntiAliasLineRGB` (N32 `libGLcore.so`, `0x0d933200` to `0x0d9336a8`) writes the line register at `0x2190` with the minor-axis slope, `trunc(dminor * 16384 / dmajor)`, in bits 31:16, and in bits 15:0 the ideal minor coordinate at the first sample with 14 fraction bits, modulo four pixels. The coverage word at `0x2194` holds two end coverages of 0 to 64 in bits 15:8 and 7:0, and the pair is committed by one 64-bit store to `0x2990`. The specification gives 2.14 for both halves in its field table (PDF page 180) and 2.12 in its register map (PDF page 169); IRIX uses 14 fraction bits. Polygon antialiasing is done in software and writes neither register. The hardware's coverage tables are ROMs; the line table has been measured on a real O2 ([pixel arithmetic](https://github.com/jamesbraid/crime/blob/main/devices/re/pixel-arithmetic.md#line-coverage-measured-on-a-real-o2)).

### Texel formats

Every requested internal format collapses onto a stored 16-bit or 32-bit texel (established, from the library's level-size routine). The type code goes into Texture.mode bits 23:20 and log2 bytes into bits 19:18.

| Stored | Texel bits | Type code | Requested formats |
|---|---:|---:|---|
| ALPHA16 | 16 | 5 | ALPHA and ALPHA4 to ALPHA16 |
| LUMINANCE16 | 16 | 7 | LUMINANCE and LUMINANCE4 to LUMINANCE16 |
| LUMINANCE8_ALPHA8 | 16 | 8 | LUMINANCE_ALPHA and the sized pairs |
| INTENSITY16 | 16 | 6 | INTENSITY and INTENSITY4 to INTENSITY16 |
| RGBA8 | 32 | 1 | RGB8, RGB10, RGB12, RGB16 |
| RGB5_A1 | 16 | 1 | R3_G3_B2, RGB2, RGB4, RGB5 |
| RGBA8 or RGB5_A1 | 32 or 16 | 1 | RGB, chosen by a context count and a global flag |
| RGBA8 or RGBA4 | 32 or 16 | 2 or 4 | RGBA, by the same tests |
| RGBA8 | 32 | 2 | RGBA8, RGB10_A2, RGBA12, RGBA16 |
| RGBA4 | 16 | 4 | RGBA2, RGBA4 |
| RGB5_A1 | 16 | 2 | RGB5_A1 |

Type code 3 is never produced. The 16-bit layouts are RGB5_A1 with alpha in bit 15, then red, green, blue; RGBA4 with red in bits 15:12; alpha in the low byte of its halfword; intensity and luminance in the high byte; and luminance-alpha with luminance high ([texel types](https://github.com/jamesbraid/crime/blob/main/devices/re/memory.md#16-bit-texel-types-4-to-8)). The subtile flag is set when a global flag and the caller's argument are both zero. Inferred: a 16-bit-colour visual textures at 5-5-5-1 and a 24-bit one at 8-8-8-8.

## Tiles, subtiles and the MTE

- **Frame-buffer tiles** are 64 KiB: 128 rows of 512 bytes (PDF page 186, inferred). Unsubtiled textures use the same layout (inferred from the row stepping of the library).
- **Subtiled textures** (established for what the library writes and reads back): 32-byte cells of four 8-byte rows, permuted within the 64 KiB tile by the same byte rule at 16 and 32 bits ([the full bit table](https://github.com/jamesbraid/crime/blob/main/devices/re/memory.md#where-a-texel-sits-inside-a-tile)). Inferred: the engine reads the same layout when `Texture.mode` bit 24 is set, and plain 512-byte rows when it is clear. The kernel places mip levels of 128 texels and up at fixed entries of the texture table; smaller levels share two tiles at fixed row offsets ([level layout](https://github.com/jamesbraid/crime/blob/main/devices/re/memory.md#texture-level-layout-in-the-texture-tlb)). Unknown: where levels of 16 texels and below sit with bit 24 clear.
- Texels reach memory as CPU stores through a kernel mapping of the texture's tiles. No MTE or DMA transfer appears in the texture-image path (inferred).
- **MTE registers** (established): MODE `0x3000`, BYTEMASK `0x3008`, STIPPLEMASK `0x3010`, FG `0x3018`, SRC0 `0x3020`, SRC1 `0x3028`, DST0 `0x3030`, DST1 `0x3038`, and FLUSH `0x3078`, which takes a zero write at the end of a sequence. A START-alias write (offset plus `0x800`) of the last parameter starts the operation. Mode is `pixDepth << 8 | buffer << 2`. The X server copies with mode `0x820`, copy, source TLB B, destination TLB A, 8-bit.
- **Address word**: each SRC and DST word is a byte column in bits 31:16 and a row in bits 15:0. Columns count bytes whatever the pixel size. An end word names the last byte.
- **X server copy** (established): global set-up of BufMode, DrawMode `0x00200278`, LogicOp 3, transfer steps 1, Primitive `0x03020000`, MTE mode `0x820`, BYTEMASK and a Y step of +1. For each clip box, whole rows go to the MTE, with the remaining rows and edge columns going through the pixel-pipeline transfer path. The block is a multiple of 16 rows at 16 bits and 8 rows at 32 bits, and 256 bytes wide. The sequence ends with zero writes to MTE FLUSH and the pixel-pipeline flush. Inferred: the MTE moves only whole units of that size. The X server never writes a negative Y step. NetBSD uses -1 for overlapping downward copies.
- **Fills** (established): mode `depth << 8 | buffer << 2`, BYTEMASK, FG, the DST Y step, DST0, then DST1 through START. Stippled fills take a second pass with the stipple bit.
- **Kernel host-memory clear and copy** (established): mode `0x11` (clear, linear A, destination ECC) and `0x897` (copy, linear A to linear B, both ECC bits), in chunks of at most 128 KiB. The SRC and DST words are physical addresses that the linear TLBs map to themselves. Each pass waits until `64 - ((status >> 18) & 0x7f)` free slots reach the count it needs. The completion wait tests a constant that is always zero, so it never waits (established as code). The intended poll of the MTE-idle bit 25 is inferred. The kernel's clear ioctl `0x5606` takes the depth and destination select from the caller unchecked.
- **Kernel MTE restore bug** (established): `mte_copy` (`kernel.o`, call at `0x9b80`) passes `crimeRestore` (`crime.o`, `0x35e4`) one argument more than it reads, a leading register base, so each argument lands one place late. Inferred from the callee: after a kernel copy or clear the interrupted client's uncommitted interface-buffer entries are not replayed and the linear TLBs are left mixed. A model need not reproduce anything for this; the writes are ordinary register writes.
- **Pixel DMA** (established): graphics ioctl `0x55f2` takes a `0x28`-byte request ([its fields](https://github.com/jamesbraid/crime/blob/main/software/opengl/pixel-transfer.md#kernel-pixel-dma)) and does the same transfer as the library path, in chunks of at most 128 KiB of whole rows. Only the X server sends it. It writes either 64-bit GL vertex pairs `(y << 6) | (x << 38)` with a `0x1000` bias, or the 16-bit X vertex form. It commits with an address write through START and waits for idle with a poll limit of 500,000. The form is chosen by whether the calling context is the one the engine is bound to. An unbound caller gets the GL pairs, with the coordinates first reduced by `0x21000` and then increased by `0x1000`. Its source Y step is written to `0x20ac` as `(zoom - 1) << 28 | (stride + pixel size - width)`, and `0x20a8` is not written. A bound caller gets the X form at `0x2070` and no step write.
- **Pixel-transfer addresses** (established): a draw's source X step is the pixel byte size and its Y step is the pixel byte size plus row padding, masked to 17 bits. The commit uses the source address masked with `0x1ffff`, a 128 KiB linear window, through the START alias of `0x20a0`. Reads place the screen position in `0x20a0`, x in bits 26:16 and y in bits 10:0. Depth images use byte mask `0x38` and stencil uses `0x40` with the colour mask in bits 31:24. So byte-mask bit 3 + i enables byte i of a 32-bit pixel, and stencil is byte 3. Inferred: linear addresses are 17-bit offsets into the window. Bits 31:28 of a step register are a repeat count minus one (pixel zoom). Overlapping copies keep positive steps and reverse the rectangle's edge order instead.

## Reset and initialisation

- **Init order** (established): `0x408` is written zero and the cursor control is written zero. The interface-buffer control word takes its boot value. Then the frame-buffer TLBs are cleared, draining every eight entries, followed by the linear and texture TLBs. The clip-ID TLB is not cleared, and no register is read back before it is written. Each clear is followed by a `0x4008` write. Last come the CPU-specific thresholds, after an idle wait.
- **Early reset** (established): CONTROL `0x08` is written with the bits described above. The interrupt mask word and the status word at `0x10` are written zero, and the CPU error and memory error status words are cleared. Unknown: the meaning of bits 13:12 and 9 at the electrical level.

## Context switching

- The engine has no hardware context. The library asks for the shadow record with ioctl `0x55f3`, which maps it into the client. The kernel keeps a per-client shadow record: pixel-pipeline registers at `0x2000 + x` in the shadow, and MTE registers at `0x3000 + x`, with `0x200 + x` as the offset. Offset `0x1f0` holds a software flag word that selects which register groups reload ([its bits](https://github.com/jamesbraid/crime/blob/main/software/kernel/context.md#the-flag-word-at-record-offset-0x1f0)).
- Outgoing: save uncommitted interface-buffer entries, read the stipple pattern back if one is used, then write `0x4008`. Incoming: wait for idle, revalidate the clips, load the frame-buffer TLBs A to C and the linear TLBs A and B (and the texture TLB if needed), each with a `0x4008` write, load the global registers and then the non-global ones from the shadow, write `0x4008`, and replay the saved entries.
- **Window clip** (established): when a clip list changes, `crimeValidateClip` rewrites ClipMode `0x2010`, the screen masks `0x2020` to `0x2040` and the window offsets `0x2050` (read) and `0x2058` (draw), each offset being `(x - 0x1000) << 16 | (y - 0x1000)` of the window origin ([mask and mode pairing](https://github.com/jamesbraid/crime/blob/main/software/kernel/context.md#window-clip-set-up-in-the-kernel-crimevalidateclip)).
- **Global class** (established): the kernel's global and non-global table agrees with the specification's column (PDF pages 164 to 170) except for the null pixel-pipeline register at `0x21f0`. The kernel treats it as global, and the specification lists it as non-global. Unknown: the hardware's class for `0x20d0` and `0x21f0`.

## Software geometry (not hardware)

Lighting, colour clamping and frustum clipping run on the CPU. The engine receives only clipped, lit primitives (established). Inferred: the rasteriser needs no frustum or guard-band clipping. Window and scissor clipping use its screen masks and scissor.

## Conflicts

| Topic | Specification | Public drivers | IRIX | Status |
|---|---|---|---|---|
| DrawMode bits 9 and 8 | bit 9 dither, bit 8 logic op (PDF page 174) | NetBSD: bit 9 logic op, bit 8 dither | bit 9 logic op, bit 8 dither | Drivers and IRIX agree. The specification is inferred wrong for shipped parts |
| Interface-buffer depth | 128-entry arrays (PDF page 163) | NetBSD: 6-bit pointers, maximum level `0x3f` | overflow above 64; ring of 64 in context save | 64, inferred strongly |
| Bus-error inputs 20 and 21 | prose of 5.7.2.2: CPU 21 (PDF page 109); register table and revision notes: CPU 20, memory 21 (PDF page 233) | CPU 20, memory 21 | one handler on both | CPU 20, memory 21, inferred. Only the prose differs |
| Texture border wrap | CLAMP_TO_BORDER = 3 (PDF page 179) | none | border clamp sent as 1 | Unknown which is right |
| Identity | 1.5 = `0xb1` (PDF page 114) | NetBSD names both families | refuses `0xb1` | Shipped family `0xA`, inferred |
| Null pixel-pipeline register class | non-global (PDF page 170) | none | kernel treats it as global | The kernel view is what context save assumes. Hardware unknown |
| GBE memory window | GBE sees `0x40000000` to `0x7fffffff` (PDF page 49) | Linux: `phys >> 16` of low memory | 13-bit tile numbers | Inferred: the number is a memory offset |
| Tile entry bit 15 | not described | NetBSD sets `0x8000` on programmed tiles | set on frame-buffer tiles by the alias, ORed on texture entries | Inferred valid bit |
| Antialiased-line coordinate | 2.14 (PDF page 180) or 2.12 (PDF page 169) | none | 14 fraction bits | IRIX's format is established |

## Register map

Offsets on this page below `0x1000` in the identity, interrupt, control and memory sections are in the CRIME block at physical `0x14000000`; the renderer, TLB, pixel pipeline, MTE and status offsets (`0x400`, `0x408`, `0x1000` and up in the engine sections) are from the engine base at physical `0x15000000`. The kernel reads and writes the CRIME block in doublewords; engine registers take 32-bit stores except the 64-bit ones and adjacent pairs such as the vertex words. The offsets IRIX uses are in [kernel register use](../kernel/hardware-register-use.md#o2-crime) and in the sections above. The whole map, with widths and field positions, is in the crime repository: [CRIME](https://github.com/jamesbraid/crime/blob/main/devices/crime/registers.md), [rendering engine](https://github.com/jamesbraid/crime/blob/main/devices/re/registers.md) and [MTE](https://github.com/jamesbraid/crime/blob/main/devices/mte/registers.md).

## Reset values

IRIX depends on few. It expects CONTROL bits 13:12 clear after reset (it sets them on the R5000 family, and a reset-dump build option treats both clear as a reset) and keeps whatever the PROM left in CONTROL bits 7:0 (established). It reads bit 0 of `+0x400` before writing it (see [identity](#identity-and-address-windows)). It writes every rendering and MTE register before it uses it, so their power-on values are unknown and no shipped software depends on them. A read of each register after power-on, before any write, would settle them.

## Byte order

IRIX on the O2 runs big-endian only. CONTROL bit 8 reports endianness and no IRIX code tests it (established). Framebuffer and MTE addresses count bytes in big-endian order: a 32-bit MTE clear value puts its most significant byte at byte column 0 of each word (inferred, from the X server's tiled fills; [the clear value](https://github.com/jamesbraid/crime/blob/main/devices/mte/mte.md#the-clear-value-which-byte-lands-where)). Interface-buffer replay writes data word 0 at the register address and word 1 at address plus 4.

## Error behaviour

A bus error input runs the handler in [error and interrupt inputs](#error-and-interrupt-inputs): it captures the error words and clears the two status words by writing zero. An engine that stops draining is recovered by `crimeError` (the `0x408` write and a new control word; queued writes are lost without notice). The kernel reports overflow of the interface buffer at a level of 65 or more. IRIX has no handling of its own for an access through an invalid translation entry (established as an absence); what the hardware records for it is unknown, and a draw through an invalid entry followed by a read of the memory error status would settle it.

## Timing and ordering

The kernel relies on committed operations executing in order and on table writes waiting for earlier work: `mte_copy` rewrites the linear TLBs for the next chunk without waiting for the last copy (inferred from the specification, PDF 164 to 165 and 186). Waits poll the status word with counts of 4,096 (start-up), 500,000 (pixel DMA) and 1,000,000 (context save), with a delay call per round that is inferred to be a microsecond. How long any operation takes is unknown; only hardware timing would settle it, and no software depends on more than the bounds.

## Revision differences

- The graphics probe accepts only ID family `0xA` (CRIME 1.1 and earlier); a 1.5 part reading `0xb1` gets no graphics (above).
- The error-status decoders differ by the revision code the kernel caches, and the board revision letter comes from the ID revision nibble and `+0x400` bit 0.
- The differences IRIX makes by processor, not CRIME revision, are CONTROL bits 13:12 and the interface-buffer thresholds.
- Unknown: whether the engine itself differs between CRIME revisions. No shipped code tests for it; the CRIME 1.1 specification, not held, would settle it.

## Errata and workarounds

- The interrupt handlers count a full-buffer interrupt as spurious when its status bit is clear.
- `mte_spin` never waits and `crimeRestore` is called with a mismatched argument list (both under [tiles, subtiles and the MTE](#tiles-subtiles-and-the-mte)).
- CONTROL bits 7:5 limit speculative loads from the R10000 (specification); the kernel leaves them as the PROM set them ([the limit](https://github.com/jamesbraid/crime/blob/main/devices/re/memory.md#speculative-load-workaround-the-juice-limit)).

## Board wiring

As IRIX sees it, CRIME's interrupt inputs are MACE's sixteen (IRIX registers 4 or 5 as the MACE ISA interrupt, and the PCI driver registers input 7 and, for attached devices, inputs among 0 to 15), GBE on 16 to 19, the error inputs on 20 and 21 and the engine on 22 to 27 (above). GBE, MACE and VICE sit behind CRIME, which is the only route from the processor to memory. The pins and buses themselves are in [the CRIME page](https://github.com/jamesbraid/crime/blob/main/devices/crime/README.md#reset-errors-timing-and-wiring). The O2 motherboard routing is not in any held document; its schematic would settle it.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Register map](#register-map) |
| reset values | [Reset values](#reset-values) |
| bring-up sequence | [Reset and initialisation](#reset-and-initialisation) |
| interrupts | [Error and interrupt inputs](#error-and-interrupt-inputs) |
| DMA and descriptor formats | [TLBs](#tlbs) and [tiles, subtiles and the MTE](#tiles-subtiles-and-the-mte) |
| byte order | [Byte order](#byte-order) |
| error behaviour | [Error behaviour](#error-behaviour) |
| timing and ordering | [Timing and ordering](#timing-and-ordering) |
| revision differences | [Revision differences](#revision-differences) |
| software expectations | [Renderer interface buffer and flow control](#renderer-interface-buffer-and-flow-control) and [context switching](#context-switching) |
| pixel formats and arithmetic | [Pixel pipeline encodings](#pixel-pipeline-encodings) |
| algorithms | [Software geometry](#software-geometry-not-hardware) |
| errata and driver workarounds | [Errata and workarounds](#errata-and-workarounds) |
| board wiring | [Board wiring](#board-wiring) |

Checklist: complete

## Open items

None of these changes what shipped IRIX does; each needs the hardware or a document that is not held.

| Item | What would settle it |
|---|---|
| What `0x408` resets besides the interface buffer, and whether the TLBs survive | Queue primitives with a high stall level, write `0x408`, read status `0x4000` and the drawn frame; repeat after a TLB write |
| Power-on values of the rendering, MTE, CONTROL, `0x30` and `0x200` registers | Read each at power-on before any write |
| Effect of `0x4008` on the status pointers | Read the status word before and after the write with writes queued |
| Whether MTE completion raises the idle interrupt | Unmask input 24, run one MTE fill, read the status word |
| MTE copy whose source and destination differ in their low five address bits, and overlapping linear copies (no software issues either) | Copy a byte ramp between such addresses and read it back |
| Where mip levels of 16 texels and below sit with `Texture.mode` bit 24 clear | Draw the small levels of a map loaded without subtiling and read the pixels |
| Hardware class of `0x20d0` and `0x21f0`; meaning of address-word bit 45 | Dump interface-buffer entries after writing each register through both aliases |
| State after a reload in the middle of a primitive (the kernel never does it) | A capture of the renderer bus across a forced switch |
| Which of inputs 20 and 21 carries CPU errors | Provoke each error type and read the status word |
| Electrical meaning of CONTROL bits 13:12 and 9 | Write each bit alone and watch the processor bus |
| ECC check-bit matrix and `0x270` | Write known data, read the check bits |
| Whether the engine decodes entry bit 15 as a valid bit or an address bit | Draw through a frame-buffer entry with bit 15 clear |
| Unused step bits and a zero step | Transfers with each and a read-back |
| Interface-buffer depth in silicon (software treats it as 64) | Stall the engine, queue single writes, read the level until writes are refused |
| Depth, blend, fog and texture-filter rounding and the antialias end filter | Small known primitives read back ([pixel arithmetic](https://github.com/jamesbraid/crime/blob/main/devices/re/pixel-arithmetic.md)) |

## Cold read

Last read at 60f23a3479f1 on 2026-12-28: 3 gaps fixed (register base addresses, store widths, the window clip writes), 16 hardware-only, 8 model approximations listed below.

Hardware-only gaps are the rows of [Open items](#open-items). The QEMU model (`sgi-crime`, `sgi-origami` branch) differs from or fills in this page as follows:

- The default ID is `0xb1`, which the IRIX graphics probe refuses; the `o2` machine uses the `legacy-software` profile and reads `0xa1`.
- Only the legacy profile answers a read of `+0x400`, with 1, so only it gives revision C.
- A zero write to `+0x408` returns the control word to unprogrammed and leaves the queue.
- `+0x4008` is accepted and does nothing.
- The upper word of the interrupt mask is dropped.
- The default engine finishes each command at the write, so the level is always 0 and the full and empty handlers never run for queued work.
- A clear of a linear buffer uses the same byte lanes as a tiled one, which is unknown for linear destinations.
- ECC is not modelled; the memory-control write is stored and has no effect.

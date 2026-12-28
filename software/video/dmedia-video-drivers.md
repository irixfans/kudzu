# IRIX software for the DM2 (XT-DIGVID) and DIVO video boards

What the shipped IRIX software for two XIO video options does on the host side: the kernel driver
modules, the user-space modules and daemons, the ioctl surface, the configuration files and the
firmware download path. The hardware facts (widget identity, registers, interrupts, DMA) are in the
chips repository's [DM2](https://github.com/jamesbraid/chips/blob/main/devices/dm2/README.md) and [DIVO](https://github.com/jamesbraid/chips/blob/main/devices/divo/README.md) pages; this page keeps the software.
Labels follow [AGENTS.md](../../AGENTS.md): established, inferred, unknown.

Also known as: DMediaPro DM2, XT-DIGVID, `xtdigvid`, `libdigvid.so`, `mldaemon` (the OpenML side; the DM3 runs the
same software), the VBOB breakout box; DIVO, DIVO-DVC, `DIVO.so`, `videod` (the Video Library side). `XTHD` is a
prefix the DM2 driver inherited, and also the name of the separate HD I/O option.

## What was read

| Release / set | Files | Notes |
|---|---|---|
| DMediaPro DM2 and DM3 Software 1.1.3ml (CD set, tar sha256 `fb1d0c17…66ef`), products `ml`, `ml_xtdigvid`, `ml_xtdigvid_dev`, `vbob`, patch `SG0005254` | `usr/cpu/sysgen/IP27boot/xtdigvid.o` (sha256 `138ab548…38ae`), `IP30boot/xtdigvid.o` (`952c3d9e…772b`), `IP35boot/xtdigvid.o` (`64c024a5…1976`), `usr/lib32/mlmodule/libdigvid.so` (`aacf8d4a…c2ca`), `usr/lib32/libML.so.1`, `libMLU`, `libMLddk`, `usr/sbin/mldaemon`, `usr/bin/mlquery`, `var/sysgen/{master.d,ioconfig,mtune,system}/xtdigvid`, `usr/dmedia/bin/vbob/*`, `usr/diags/ml_xtdigvid/bin/*` | the "1.1.3ml" set is the last DM2/DM3 release held; the kernel objects were built for IRIX 6.5.21 and later. the build on Discreet's older Octane2 media is [compared below](#the-older-dm2-build-on-discreets-media) |
| DIVO and DIVO-DVC software 2.4, products `divo`, `divo_6511m` (tardist sha256 `9f2b273a…643f`) | `usr/cpu/sysgen/IP{27,30,35}boot/divo.a`, `divo_al.o`, `mdivo.o`, `usr/lib32/dmedia/video/DIVO.so` (`0d506518…6eb02`), `usr/dmedia/bin/DIVO/*`, `usr/dmedia/ucode/DIVO/*`, `etc/init.d/initdivo`, `var/sysgen/{master.d,ioconfig,system}/divo*` | the 6.5.11m overlay is what is read for the objects; the base product's configuration files for the rest |
| IRIX 6.5.30 overlays | `usr/etc/videod`, `usr/lib32/dmedia/arch/{directvl,videodvl}/libvl.so.1`, `usr/include/dmedia/vl_divo.h`, `sbin/hinv` | the VL stack on the base media |
| IRIX 6.5.21 overlay CDs, all four | every product's file list; `usr/etc/videod`, `usr/sbin/videoout`, `usr/lib32/dmedia/video/DIVO.so` | which VL modules that release ships |
| Discreet Flame 7.6 OCT2 CD (sha256 `505e8393…6a119`), `flame76_oct2/IP30`, product `xtdigvid` | `IP30boot/xtdigvid.o` (`7cb40755…bdfcd`), `usr/lib32/mips4/dmedia/libdigvid.so` (`5c8422f3…0480`) | the older DM2 build |
| SGI *HD Graphics-to-Video Option Owner's Guide*, 007-3868-001, chapters 1 and 3 | | how the graphics-to-video output is configured |

The option products are in `root/dmediapro-dm2-1.1.3ml/` and `root/divodvc-2.4-6.5.11m/`, taken out of the CD images. The new binaries are outside the configured inventory scope, so the inventory tables are not regenerated.

## Two different stacks

| | DM2 / DM3 (XT-DIGVID) | DIVO / DIVO-DVC |
|---|---|---|
| API | OpenML (`libML`, ML modules in `/usr/lib32/mlmodule`) | Video Library (`libvl`, `videod`, device module `DIVO.so`) |
| Daemon | `mldaemon` (no `dmdaemon` exists in either set or on the 6.5.30 base media) | `videod`; the boot script `initdivo` starts it by running `divo_cmd` |
| Kernel driver prefix | `xtdigvid_` (`master.d` flags `ocsn`) | `divo_` (`ocsn`) and `divo_al_` (`cso`, needs `kdsp` and `divo`) |
| ioconfig line | `12 14 -1 -1 xtdigvid 0 0x6d687767` | `12 10 -1 -1 divo 0 0x6d687767` |
| Device nodes | `/hw/video/xt-digvid/` (`pipe0`, `pipe1`, and the board node `xtdigvid`) | under the board's hwgraph vertex |
| Firmware | eight FPGA files, downloaded by user space over PIO | an ELF for an on-board MIPS, FPGA files, all burned into on-board flash by user space |

The ioconfig fields are class 12 (`INV_VIDEO`, established in [hinv-codes.tsv](../../references/hinv-codes.tsv)), type 14 or 10, and the ioctl number `'mhwg'`; the type names
`INV_VIDEO_XTDIGVID` and `INV_VIDEO_DIVO` are the comment in each shipped ioconfig file. Established.

## DM2 kernel driver (`xtdigvid.o`)

Established unless marked. ELF64 big-endian relocatable, n32 mips4, with a symbol table and line tables, 35 sections, text 0x40678 bytes.

- Registered as a Crosstalk widget driver for part `0xc102`, manufacturer 682, prefix `xtdigvid_` (`xtdigvid_reg`, text 0x0; same immediates in all three platform objects). `xtdigvid_reg` also creates the hardware-graph path
  `video/xt-digvid` and validates the tunable `xtdigvid_hub_io_crb_cnt` (0 to 15).
- Entry points: `xtdigvid_attach`, `xtdigvid_detach`, `xtdigvid_open`, `xtdigvid_close`, `xtdigvid_map`, `xtdigvid_unmap`, `xtdigvid_ioctl`, `xtdigvid_poll`, `xtdigvid_dma`, `xtdigvid_dma_abort`, `xtdigvid_post_event`, `xtdigvid_unload`, `XTDV_restart`,
  three interrupt handlers ([what they acknowledge](https://github.com/jamesbraid/chips/blob/main/devices/dm2/interrupts-status.md#2-interrupt-sources-and-their-acknowledgement)), `xtdigvid_idbg_register` (debugger commands `xtdv_brd`, `xtdv_brds`, `xtdvlog`, `xtdvslog`, `xtdvsdump`, `sortxtdvlogs`, `resetxtdvlogs`). The idbg routines dump the whole per-board state.
- Board state is 0x14860 bytes with a magic word `0x6d616731` ("mag1") at the start and `0x6d616732` ("mag2") at offset 0x14858; each of two pipes is a 0xa368-byte record starting at board offset 0x50, with the same magics.
- Device nodes: `pipe0` and `pipe1` character devices under the board vertex, mode 0666, plus `xtdigvid` (board node); the open, close, map and poll routines test a vertex-type word (1 pipe, 2 board).
  A pipe can be opened once at a time ("pipe already opened"). The ML module maps the board's 16 MiB window through the board node.
- ioctl commands: family `0x68647601` to `0x68647620` (bytes "hdv" and a number; the user module issues 24 distinct values: 0x01 to 0x07, 0x09, 0x0b, 0x0f, 0x12 to 0x14, 0x16 to 0x20; the library's `read_word` uses 0x01 and `write_word` 0x02).
  `0x14` is the VBOB message write. Every command number, its 168-byte argument block, effect and error codes are in
  [the ioctl contract](dm2-ioctl.md#2-command-table).
- Attributes exported to the hardware graph: `irix_unit` (from ioconfig) and `dm_index`; the NIC text is attached to the board vertex and read by `usr/diags/ml_xtdigvid/bin/xtdigvid_hinv` with `attr -g _nic`.
- Events: a per-pipe event queue with a mask, posted by the interrupt code and read through `xtdigvid_poll`: TRANSFER_ERROR(BUFFERS_ABORTED), CLINK_DATA_RCVD, VBOB_CLINK_ACK, SYNC_GAINED, SYNC_LOST, XFER_FAILED,
  SEQUENCE_LOST, TRANSFER_COMPLETE(ust/msc), STREAM_STOP, STREAM_START (the strings the post routine prints).
- Tunables (`var/sysgen/mtune/xtdigvid`): static `xtdigvid_hub_io_crb_enable` 1, `xtdigvid_hub_io_crb_cnt` `0xf 0x4 0xf`, `xtdigvid_xbow_arb_reg_enable` 1, `xtdigvid_siglost_timer` 175; run-time `xtdigvid_enable_event_log` 1,
  `xtdigvid_debug_level` 0. The `system` fragment is `USE: xtdigvid`, with a comment that the board is for XIO-based systems only.
- What `xtdigvid_dma` does, from the map RAM to completion, is in [the DMA page](https://github.com/jamesbraid/chips/blob/main/devices/dm2/dma.md#4-sequence).
- The driver uses the DMS fifo interface (`dms_open`, `dms_fifo_attach`, `dms_fifo_deq`, `dms_fifo_get_user`, `dms_set_callback`), `userdma`/`undma`, `uvaddr_to_alenlist` and `xtalk_dmamap_*` for user-buffer DMA, and kernel UST (`get_ust`,
  `update_ust`, `ust_to_nano`).
- The platform objects differ in the Origin builds' use of the hub CRB tunables; the IP30 object hard-codes the Xbow arbitration register addresses ([PIO window and registers](https://github.com/jamesbraid/chips/blob/main/devices/dm2/README.md#2-pio-window-and-register-map-reachable-from-the-driver-dm2)).

## DM2 user side

- **`libdigvid.so`** is an ML device-dependent module (the ML "DDK": `ddConnect`, `ddOpen`/`ddClose`, `ddGetCapabilities`, `ddIdentifyJack/Path/Param`, `ddInterrogate`...). It exposes the jacks and paths of two pipes, the custom controls (LUTs, edge-enhance and
  frame-flip modes, loopback, genlock state and error status, colour-converter filter, VBOB reinit, custom video format) and wraps the `hdv` ioctls (`read_word`, `write_word`, VBOB message write, set and get MCS info).
- **Firmware download is here, not in a daemon** (details and register values on [the FPGA load page](https://github.com/jamesbraid/chips/blob/main/devices/dm2/fpga-load.md)): `xthd_program_xilinx` (n32, virtual address 0x416570 in the shipped build) maps the 16 MiB window, builds the file
  name `%s/usr/dmedia/ucode/xtdigvid/%s.mcs` from `_XTDIGVID_MCS_ROOT` (default root `/`), reads the Intel HEX records with `xilinx_load_intel`, and calls one of two start/byte/stop routines chosen by the kind field of the per-FPGA record in `xthd_fpga_info` (28 bytes each, eight records).
  `xhdInit` loads them in the order GIF (table record 0), CLINK (7), HDOC (5), OXCC (3), UNPACKER (2), VIF (6), PACKER (1), IXCC (4); the GIF is first because the others are configured through it ([the table](https://github.com/jamesbraid/chips/blob/main/devices/dm2/fpga-load.md#1-the-info-table-xthd_fpga_info-l-0x41fca8-8-records-of-28-bytes-e)).
- **`mldaemon`** (`/usr/sbin/mldaemon`, started by `etc/init.d/mldaemon`, switched by `chkconfig mldaemon`, links `rc2.d/S98mldaemon`, `rc0.d/K02mldaemon`) daemonises, and creates and manages a shared segment
  (`/tmp/.ml32DaemonSharedCapabilites`, symbols `CreateSharedSegment`, `_mlOSDiscoverLocalSystem`, `_mlOSDiscoverLocalDevices`) holding the capabilities `libML` collected from the modules in `/usr/lib32/mlmodule` (`_MLMODULE_ROOT` overrides the directory).
  It never opens a board. `libML` complains "daemon not ready yet" and "daemon mismatch with library" when the segment is missing or stale.
- **`mlquery -i`** prints the inventory line `XT-DIGVID Multi-standard Digital Video: controller %d, unit %d, version 0x%x`. `usr/diags/ml_xtdigvid/bin/xtdigvid_hinv` reads the NIC attribute and prints name, part number, serial number, unit and `dm_index` for each
  board found under `/hw` (`find /hw -type c -name xtdigvid`).
- **VBOB tools** (`usr/dmedia/bin/vbob/`): `vbob_config`, `vbob_flash` (the patch ships a newer one, 65,856 bytes), `vbob_update1`/`vbob_update2` (shell scripts), plus the diagnostics `vbob_reset`. The firmware set is under `usr/dmedia/ucode/vbob/`.
  `vbob_flash` opens `/hw/video/xt-digvid/` (string in the binary) and its code holds the message ioctl `0x68647614` among others
  ([the scan](dm2-ioctl.md#8-unknowns-and-what-would-settle-each)), so it reaches the box through the board over the same channel (**inferred**). The flash protocol itself is **unknown**; reading `vbob_flash` would settle it.
- Diagnostics: `xtdigvid_confidence`, `xtdigvidtst`, `dv_memtovid`, `dv_vidtomem`, `dv_vidtogfx`, `dv_vidtocmp`, `dv_flapper`, `check_ustmsc`, `diff_images`, and test patterns; their environment switches
  (`_XTDIGVID_NO_VBOB_SUPPORT`, `XTDV_IGNORE_SEQLOST`, `_XTDIGVID_TEST_INPUT`, `_XTDIGVID_TEST_OUTPUT`, `XTDIGVID_DEBUG`) are in the Discreet repository's switch tables.

## DIVO software

- **Kernel**: `divo.a` has seven members (`divo.o`, `divo_init.o`, `divo_ioctl.o`, `divo_intr.o`, `divo_dma.o`, `divo_flash.o`, `divo_idbg.o`) plus `divo_al.o` (audio, depends on `kdsp`) and `mdivo.o` (diagnostics). The private ioctls (base `0x64767300`), the mailbox and the interrupt packets are in
[the LINC register map](https://github.com/jamesbraid/chips/blob/main/devices/divo/linc-register-map.md#7-private-ioctl-numbers), the capture path in [video input](https://github.com/jamesbraid/chips/blob/main/devices/divo/video-in.md#3-what-the-host-sends-for-one-capture). `divo_init` registers a **PCI** driver,
  `pciio_driver_register(0x10a9, 2, "divo_", 0)`, adds NIC entries, creates the hardware-graph path, and adds idbg commands. Attach maps the board through `pciio_piomap_alloc`, initialises the Bridge for the board, allocates two interrupts
  (`divo_intr_0`, `divo_intr_1`) and registers two error handlers. Established.
- **User**: `DIVO.so` is the VL device-dependent module (`usr/lib32/dmedia/video/DIVO.so`, loaded by `videod`). It owns the flash and firmware logic: `divo_read_firmware` (reads an ELF), `divo_flash_get_section_info`,
  `divo_flash_write_{elf,rpc,rpc2,vidif,vidif28,vpacker,vpacker2,apacker,bootinfo}`, `divo_flash_verify_checksum`, `divo_flash_erase`, `divoCheckFlash` (run at start, `_DIVO_CHECK_FLASH`), `divoDumpFirmware`, `divoLoadDVPacker`,
  `_divoLoadPackerUcode` and `divo_xilinx_load_intel`. Flash is updated only when the disk and PROM sections differ ("flash not updated (disk and prom sections are same)"). Established (strings and symbols).
- **Boot**: `etc/init.d/initdivo` (switched by `chkconfig initdivo`) runs `divo_cmd` in the background, which "just contacts the server" so that `videod` checks the flash and initialises the boards; the script's comment says this is required for DIVO audio and for `hinv` to be correct. Established (readable script).
- **Tools** (`usr/dmedia/bin/DIVO/`): `divo_cmd`, `divo_reset`, `divo_ee`, `divo_memtovid`, `divo_vidtomem`, `divohinv`, `flashdivo`, `flashalldivo` (and a `28` variant), `dvparse`; diagnostics under `usr/diags/DIVO/bin` including per-block dump tools (`csc_dump`, `genlock_dump`, `rpc_dump`, `sdti_dump`, `vidif_dump`, `vip_dump`).
- **Firmware files** (`usr/dmedia/ucode/DIVO/`): `divofw`, `divofw.2925`, `divofw.dvc` (ELF, big-endian MIPS, mips2), `lincprom` (boot PROM image), `divolog.sym`, `rpc*.mcs`, `vidif*.mcs`, and about 50 1344-byte packer files (`.pb`, `.ub`).
- The generic `videod` contains no DIVO-specific strings: the device-dependent code is in `DIVO.so`.

## What `hinv` prints

`hinv` picks the line from the inventory entry: class 12, then a table indexed by type (6.5.30 `/sbin/hinv`, sha256
`4f430d6c…41d7e7`, table at `0x1000cd48`). Established; the 6.5.7m source of `hinv` agrees for types 10 and 13 and predates 14.

| Type | Line | Values |
|---|---|---|
| 14, XT-DIGVID (`0x10004c64`) | `XT-DIGVID Multi-standard Digital Video: controller %d, unit %d, version 0x%x` | the entry's controller, unit and state |
| 13, HD I/O option (`0x10004c88`) | `XT-HDIO Video: controller %d, unit %d, version 0x%x` | as above |
| 10, DIVO (`0x10004d74`) | `DIVO Video: controller %d unit %d: ` and one word per pipe | decoded from the state, below |

For DIVO, pipe 0 takes the low half of the state word and pipe 1 the high half. Bits 1:0 pick `Input`, `Dual-In`,
`Output` or `Dual-Out`, with bit 1 inverted for pipe 1, so a state of 0 prints `Input, Output`. Bits 5:4 add DVCPro
(codec, encoder or decoder) and bits 7:6 MPEG-II in the same three forms.

## The older DM2 build on Discreet's media

Discreet's Flame 7.6 OCT2 CD carries an earlier `xtdigvid` built for dmSDK, not OpenML: the module is
`libdigvid.so` under `/usr/lib32/dmedia/dmmodule/`. Established from its IP30 objects, compared at command-number level:

- The kernel's jump table has 29 entries, commands `0x68647601` to `0x6864761d` (1.1.3ml has 32), with the same seven
  numbers falling to `xtdigvid_eval_ioctl`. `xtdigvid_ioctl` is at `0xc348`, the table at `.rodata` `0x1868`.
  The argument block is still 168 bytes and `'mhwg'` is still handled first.
- A block whose first word has bit 7 set goes to `xtdigvid_sim_ioctl` (`0xc7b0`), which 1.1.3ml does not have.
- The library issues 20 commands: the 1.1.3ml set without `0x0f` (get NIC), `0x1e` and `0x1f` (custom format) and `0x20` (log).
- Argument layouts inside the block were not compared (**unknown**; diffing the handlers would settle it).

The 6.5.21 overlays ship their own `DIVO.so` (sha256 `7a3f024b…1339`), not the 2.4 build read above.

## The VL server (`videod`), and what a graphics-to-video output needs of it

Read from the 6.5.30 overlay builds `usr/etc/videod` (sha256 `48b7a41bb90989fa1385f57652fcf384c47e3dd52912013fc42840b6629bf131`, N32 with a symbol table), `usr/lib32/dmedia/arch/videodvl/libvl.so.1` (`2d559bbdccf5c90a94eff2f4a74382472e93e708b31709abe29cc09e4f4ccadb`) and `usr/lib32/dmedia/video/mvp.so` (`f27c4fb092655b855155dbd87e4002e021282f9fc6d8167d88e4ea2a5c23ec2c`), the IP27 kernel objects and `unix.IP27`, and `usr/gfx/gfxinit`. The start-up script is held only from the 6.5 base media (`etc/init.d/videod`); no later copy is in the files read.

### Start-up

- **Established** (the base-media script). `etc/init.d/videod start` runs the video part of `MAKEDEV` (to link `/dev` names to the hardware-graph video nodes), then starts `/usr/etc/videod` in the background if `chkconfig videod` is on and the file is executable. With the window system on it sets `DAEMON=1` for the daemon.
- **Established** (`main`, 0x1000cb40-0x1000cf48). The daemon sets up its tables (`OsInit` 0x100211f0, `InitClientResources` 0x100102b0, `InitControls` 0x100086c0, `ResetPathPrivates` 0x1000f870), then calls `InitDevices` (0x1001bf00, call at 0x1000ccf8). It reads the device count the scan left at +4 of the device table (0x1000cd00) and, if it is not above zero, calls `FatalError` (0x10021010) with "no devices found" (string 0x100242e8, call at 0x1000ced8), which ends the daemon. Only after that does it load the factory and system control defaults (`restoreFactoryControls` 0x10009460, `restoreSystemControls` 0x100093d0, which reads `/usr/etc/video/videod.defaults`), start the window-system side (`InitWindowSystem` 0x1001b940) and the connection block, and enter `Dispatch` (0x1000a980).
- **Established** (`InitDevices`, 0x1001bf00-0x1001c4f4, and the loader at 0x1001c730). Devices come only from shared objects. The scan opens each directory of a search list, takes the entries whose names end in `.so` and calls the loader for each. The default list is `/usr/lib32/dmedia/video` (string 0x100246b0); the environment variables `_VL_ROOT` and `_RLD_ROOT` (0x100246d8, 0x100246e8) add to or replace it (**inferred** from the order of the `getenv` calls; the list handling is a colon-split at 0x1001bf8c-0x1001c068), and `_VL_DEBUG` (0x100246c8) turns on a "Loading DSO" message. The loader builds `<dir>/<name>.so` (0x10024740), `dlopen`s it, then looks up symbols whose names it builds from the module name with the formats `%sExtensions` (0x100247a0), `%sDeviceInfo` (0x100247b0) and `%sBind` (0x10033ed8). A failed `dlopen`, a missing symbol and a version mismatch each print their own message ("loadDSO: Cannot load", "Cannot find symbol", "is not the same version as videod"). `AddDevice` (0x1001cbf0) registers what the module returns; the messages "Unable to open device %s for %s." (0x100246f8) and "Unable to add device %s" (0x10024720) show that opening the hardware is the module's job.
- **Established** (loader, 0x1001c884-0x1001ca64; `InitDevices`, 0x1001c3c0-0x1001c4b4). `<name>DeviceInfo` is required: its words at +8 (an init routine) and +12 (a record) must be non-zero, and the record's first word must be 6, the interface version. The record's fourth word is a load pass: `InitDevices` runs passes 0 to 3, loading the modules that ask for that pass, then one pass for the rest. `<name>Extensions` and `<name>Bind` are optional; without a `Bind` the built-in one (0x1001c660) is used. `DIVO.so` exports `DIVODeviceInfo` (init `divoInit`, version 6, pass 0) and `DIVOBind`. `mvp.so` exports neither form, and never meets this daemon: the 6.5.21 file lists install `mvp.so` on IP32 only and this `videod` everywhere but IP32.
- **Established** (the dynamic symbol table of `videod`). The daemon imports no inventory routine (no `getinvent`, `setinvent` or `scaninvent`); its device knowledge is entirely in the modules it loads.

### What the held media offers a graphics-to-video output

- **Established** (the file lists of the four 6.5.21 overlay CDs). The VL device modules that release ships are `mvp.so` (IP32), `DIVO.so`, `evo.so`, `ev1.so`, `impact.so`, `mgv.so` and `Sirius.so`. None is for a GVO; its files there are display formats (`HDGVO_*.vfo`), a combiner rule file (`dg4_ddo_gvo.def`) and diagnostics. The 6.5.30 and 6.5 base extractions add only `vino.so` and a debug `impactcomp.so`.
- **Established** (text search for GVO and DGO over `usr/gfx`, `usr/lib/X11/dyDDX`, `usr/lib32/dmedia`, `usr/etc`, `usr/sbin`, `usr/bin`, `etc`, the 6.5.30 `IP27boot` objects and `unix.IP27`). The strings occur only in `gfxinit` ("GVO option detected"), `ircombine`, `setmon`, the four `kona*.so` X modules and the display firmware. The kernel objects and the linked IP27 kernel have no GVO text, so no separate GVO or video kernel driver exists in this release: the option is attached by the display driver and the display firmware.
- **Established** (`kona_inventory_board`, `kona_edtinit.o` in `IP27boot/kona.a`, text 0x2ec-0x380). The display driver makes one inventory call per pipe: class 7 (graphics), with the type, controller, unit and state read from the board record at +0x88c, +0x890, +0x888 and +0x894. No other member of `kona.a` calls the inventory routine, so there is no call for a video option and none in class 12 (video). The `INV_VIDEO` entries come from the video drivers (the DIVO and XT-DIGVID types in [hinv-codes.tsv](../../references/hinv-codes.tsv)). **Inferred:** a GVO does not appear in `hinv -c video`; Discreet's installer lists that class only to look for a Sirius (read from the installer script's own logic, not from a binary here).
- **Established** (007-3868-001). The HD GVO sends images that are in the graphics pipe out as video. It is set up as the `HDGVO` channel of the Video Format Combiner (`ircombine -gui`), with its format, colour space and sync source chosen there; the guide names no VL step.
- **Inferred:** an application puts a picture on a GVO by drawing it, and the combiner channel carries it out, so a player needs GL and the video-control setup, not a VL node. Which calls the Inferno player makes during playback is **unknown** (no trace or player binary was read); a trace on a system with a GVO would settle it.
- **Inferred** (from the module list and the start-up rule): an Onyx2 with a DG5-2 display and a GVO, and no other video option installed, gives `videod` nothing it can load, so it ends on "no devices found" before it serves a client. The `vlOpenVideo failed` / `Bad server passed as parameter` console text a player prints is the generic VL failure described in the next section: it shows that the player makes a VL call at start-up, not that its picture goes through VL. Discreet's own device detection, which counts ML, VL and DVS devices, is on [the DIVO page](https://github.com/jamesbraid/chips/blob/main/devices/divo/README.md#3-where-inferno-chooses-the-device-and-where-it-complains).

Names asked under: Onyx2 DG5-2 with GVO, IRIX 6.5.21, `videod`, "GVO node", `vlOpenVideo`/`vlGetNode` failing, `vlinfo` "can't open server", Inferno, Flame.

### Why the open fails when `videod` is not serving

- **Established** (`libvl.so.1`, 6.5.30). `vlOpenVideo` (0xc40c810) connects with `_vlConnectServer` (0xc406de0), using the socket path prefix `/tmp/.vs-unix/vs` (0xc4140e8) and the environment variable `VLSERVER` (0xc414cf0); it never starts the daemon. If the connection call fails it frees its record and sets error 11 (0xc40cf5c-0xc40cf70). After the connection it installs an error handler with `setjmp`, sends the client prefix and reads the 8-byte setup reply (0xc40c920-0xc40ca1c); a transport failure there takes the `longjmp` path and sets error 10 (0xc40c978). A reply from a server with a different protocol revision prints "client is protocol rev %d, server is rev %d" (0xc414d48), and a server that refuses the client prints "connection to \"%s\" refused by server" (0xc414d88).
- **Established** (the message table at 0xc414df0, indexed by error number): 10 is "VL: Bad access to the library", 11 "VL: Failed allocation of resource or memory", 20 "VL: Bad server passed as parameter". Every later `vl*` call checks its server with `_vlServerTagValid` (0xc40c380), which returns zero for a null server or one without the library's tag, and the check reports error 20. So a program that ignores a failed `vlOpenVideo` and carries on prints "Bad server passed as parameter" for each following call.
- **Inferred:** with no `videod` running, or one that ended on "no devices found" before it served a connection, the open fails and every later call reports error 20.

## Unknown, with the route

| Unknown | Route |
|---|---|
| Fields left open in the ioctl blocks (jack block, event payload, three raster halfwords) | [listed with their routes](dm2-ioctl.md#8-unknowns-and-what-would-settle-each) |
| Argument layouts of the older Flame 7.6 OCT2 DM2 build | diff its handlers against the 1.1.3ml ones |
| The VBOB flash protocol | read `vbob_flash` |
| The calls the Inferno player makes to show a picture on a GVO | trace it on a system with a GVO |

## Behaviour checklist

Hardware behaviour belongs to the chips [DM2](https://github.com/jamesbraid/chips/blob/main/devices/dm2/README.md) and [DIVO](https://github.com/jamesbraid/chips/blob/main/devices/divo/README.md) pages; rows about it point there.

| Section | Answer |
|---|---|
| register map | Not applicable: hardware; [DM2 registers](https://github.com/jamesbraid/chips/blob/main/devices/dm2/registers.md) and [the LINC window map](https://github.com/jamesbraid/chips/blob/main/devices/divo/linc-register-map.md) |
| reset values | Not applicable: hardware; on the DM2 and DIVO pages |
| bring-up sequence | [DM2 user side](#dm2-user-side), [DIVO software](#divo-software) and [videod start-up](#start-up) |
| interrupts | Not applicable: hardware; [DM2 interrupts](https://github.com/jamesbraid/chips/blob/main/devices/dm2/interrupts-status.md) and [LINC interrupt packets](https://github.com/jamesbraid/chips/blob/main/devices/divo/linc-register-map.md) |
| DMA and descriptor formats | Not applicable: hardware; [DM2 DMA](https://github.com/jamesbraid/chips/blob/main/devices/dm2/dma.md) and [DIVO capture](https://github.com/jamesbraid/chips/blob/main/devices/divo/video-in.md) |
| byte order | Not applicable: hardware; on the DM2 and DIVO pages |
| error behaviour | [why the open fails](#why-the-open-fails-when-videod-is-not-serving) and [the ioctl error codes](dm2-ioctl.md#2-command-table) |
| timing and ordering | Not applicable: hardware; on the DM2 and DIVO pages |
| revision differences | [the older DM2 build](#the-older-dm2-build-on-discreets-media) |
| software expectations | [DM2 kernel driver](#dm2-kernel-driver-xtdigvido), [what hinv prints](#what-hinv-prints) and [the ioctl contract](dm2-ioctl.md) |
| errata and driver workarounds | Not applicable: the quirks found are hardware ones, on the DM2 and DIVO pages |

Not applicable (pixel formats and arithmetic, algorithms, board wiring): hardware, on the DM2 and DIVO pages.

Checklist: complete

## Cold read

Last read at b672ac0feea6 on 2026-12-28: 8 gaps fixed, 0 hardware-only, 0 model approximations listed below.

Read against the QEMU manual pages and models for the two boards at `d9d70dba130c` (`sgi-xt-digvid.c`, `sgi-divo.c`).
The boards' hardware gaps and model approximations are on the chips pages' own cold reads. The four rows under
[Unknown, with the route](#unknown-with-the-route) stay open; none changes what a device model has to do.

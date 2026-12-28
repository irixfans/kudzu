# Fibre Channel driver objects in the 6.5.30 boot sets

This page is about how IRIX sees SGI's native XIO Fibre Channel board: which driver binds it, what `hinv` prints, where it sits
in the hardware graph, what configures it into a kernel and on which machines. The board is the XT-FC-2P (Origin 2000, Origin 200,
Onyx2) or X9-FC-2P (Octane), its chips are Adaptec AIC-1160 (PCI `0x9004:0x1160`, SGI's inventory code `INV_FCADP`, internal
name "Emerald"), and the driver is `fcadp`. The chip's registers, rings and microcode are in
[the XIO Fibre Channel datasheet in the chips repository](https://github.com/jamesbraid/chips/blob/main/devices/xio_fc/README.md).

It is not the QLogic PCI Fibre Channel card (`qlfc`, ISP2100/2200/2300, "Fibre Channel QL2200A" in `hinv`), and not `ql`.

## Driver objects

File lists of `usr/cpu/sysgen/IPnnboot/`, the same members in 6.5.22 and 6.5.30 on every platform (established):

| Object | Members | What it is | IP27 | IP30 | IP35 | IP32 |
|---|---|---|---|---|---|---|
| `fcadp.a` | `fcadp.o`, `hwconfig.o`, `hwintr.o`, `hwlip.o`, `hwtrans.o`, `hwutil.o`, `ulmutil.o` | the AIC-1160 host-adapter driver | yes | yes | yes | no |
| `fcidbg.o` | | kernel debugger commands for `fcadp` (an empty stub on IP35) | yes | yes | stub | no |
| `fcal.o` | | no code: two tables between loop IDs and arbitrated-loop addresses (`tid_to_alpa`, `alpa_to_tid`), used by both `fcadp.o` and `qlfc.o` | yes | yes | yes | yes |
| `qlfc.a` | `qlfc.o`, `ql2100_fw.o`, `ql2200_fw.o`, `ql2300_fw.o` | QLogic Fibre Channel driver and its firmware; `qlfcstubs.a` sits beside it | yes | yes | yes | yes |
| `ql.o`, `qlidbg.o` | | QLogic parallel SCSI (ISP1040 and later), not Fibre Channel: it downloads `risc_1040` firmware | yes | yes | yes | no |

## What binds the board

`fcadp` is a plain PCI driver: it registers vendor `0x9004`, device `0x1160` and attaches once per chip, so a two-port board gives
two controllers, each on its own Bridge slot (established: `fcadpinit` and `fcadpattach` in 6.5.30 `unix.IP27` at
`0xc00000000036eedc` and `0xc00000000036ef94`, `unix.IP30` at `0xa800000020343348` and `0xa800000020343400`; IRIX 6.5.7 source).
It never touches XIO itself; the Bridge code below it does.

It also reads the board's one-wire (NIC) label. A part number starting `030-0927-` (the XT-FC-2P) makes it hand the Bridge's
read-response buffers to slots 0 and 1, four each. A label containing `FIBRE_CHANNEL` makes it ask for high PCI priority
(established: both strings are in `unix.IP27` and `unix.IP30`; what the driver does with them is from the 6.5.7 source). The X9-FC-2P
is part 013-2119, so the first does not apply to it.

## What `hinv` prints

`Integral SCSI controller N: Version Fibre Channel AIC-1160, revision R`, where R is the chip's PCI revision ID, left off when
it is 0. The driver files each port as a SCSI controller with state `INV_FCADP` and the revision as the unit (established: IRIX
6.5.7 source; the string is in the shipped 6.5.30 `sbin/hinv`). Owners' `hinv` output shows revision 2 and sometimes 1
([product identity](https://github.com/jamesbraid/chips/blob/main/devices/xio_fc/README.md#product-identity)). `hinv` also has "FIBRE CHANNEL" in its table of Origin 2000 I/O board names.

## Hardware graph

Each port is `.../pci/S/scsi_ctlr/0`, where S is its Bridge slot, 0 or 1; `fcadp` adds `scsi_ctlr/0` under the PCI function
and then the usual targets and LUNs (established: `fcadp_ctlr_add`, `unix.IP27` `0xc00000000036ed2c`).

- Origin 2000 and Onyx2: `/hw/module/N/slot/ioM/fibre_channel/pci/{0,1}/scsi_ctlr/0` (established: posted from real systems,
  [the datasheet's sources](https://github.com/jamesbraid/chips/blob/main/devices/xio_fc/README.md#sources)). The `fibre_channel` part is the board's NIC name lower-cased with punctuation turned to
  `_`, so a board without that name gets a different path (established: IRIX 6.5.7 source).
- Octane: the usual crosstalk form, `/hw/node/xtalk/W/pci/S/scsi_ctlr/0` with W the XIO widget (inferred from how the IP30 kernel
  names other XIO PCI boards; no listing of this board on an Octane is held, and a published `find /hw` or `ioconfig.conf`
  from one would settle it).

## Kernel configuration

The master file `var/sysgen/master.d/fcadp` (revision 1.9, the same in installed 6.5.22 and 6.5.30 systems) reads: flags `nsc`,
prefix `fcadp`, depends on `scsi`, thread class `scsi`, and three tunables, `fcadp_hostid = 125` (the loop ID the port asks for),
`fcadp_host_unfair = 0` and `fcadpdebug = 0`. `fcidbg` depends on `idbg` and `fcadp` (established).

In the system file:

| System | Line for `fcadp` | Kernel | Label |
|---|---|---|---|
| IP30 | `VECTOR: module=fcadp`, next to `USE: fcal` (installed 6.5.30 `var/sysgen/system/irix.sm`) | 6.5.22 and 6.5.30 `unix.IP30` link `fcadp` | established |
| IP27 | the IRIX 6.5.7 configuration template gives IP30 and the Origin family the same line; no installed 6.5.30 IP27 file was read | 6.5.22 and 6.5.30 `unix.IP27` link `fcadp` | inferred for the 6.5.30 line |
| IP35 | none, in installed 6.5.22 and 6.5.30 files | 6.5.22 and 6.5.30 `unix.IP35` link `qlfc` and `ql` but not `fcadp` | established |

So the IP35 boot set carries `fcadp.a`, but the installed IP35 configuration does not ask for it.

## Machines and releases

SGI's *Fibre Channel PCI Option Board and XIO Option Board User's Guide* (007-3633-006, Table 1-4 and printed page 12) lists:

| Board | Machines | IRIX |
|---|---|---|
| XT-FC-2P, 030-0927-00x, copper | Origin 2000, Origin 200 GIGAchannel, Onyx2 | 6.4.1 with the June 1999 patch set, or 6.5 and later (established) |
| X9-FC-2P, 013-2119-00x, copper | Octane | the same (established) |

The optical XT-FC-2POPT-B and X9-FC-2POPT-B (6.5.16 and later; Origin 3000 X-brick and Octane2 among them) are different boards,
and which controller they carry is unknown (a photograph or `hinv -mv` of one would settle it). So no AIC-1160 board is listed for
Origin 3000. The driver still ships and links in 6.5.30, the last release, for IP27 and IP30.

Whether Octane2 takes the copper board is unknown: the guide lists it only against the optical one, while a Discreet installation
guide shows an AIC-1160 in an Octane2 ([product identity](https://github.com/jamesbraid/chips/blob/main/devices/xio_fc/README.md#product-identity)). The board line of `hinv -mv` from such a
machine would settle it.

## Residual-info block and the untransferred count (XT-FC-2P, `fcadp`)

Search names: XT-FC-2P, `fcadp`, `sh_get_residual_length`, "residual mismatch", residual-info block at response offset 0x80, SG cache, `sg_cache_ptr` 0x8 (flat) and 0xb (list). Read from the 6.5.7 `fcadp` source and from the 6.5.30 IP27 `fcadp.a` (`hwutil.o` `sh_get_residual_length` 0x32f4, `fcadp.o` `fc_scsi_complete` 0x5438); the shipped routine has the same structure as the source. Established.

- **When it runs.** Only when a command ends with an FCP_RSP frame (`fc_scsi_complete`, call at `fcadp.o` 0x5504). The driver first takes `sr_resid` from the FCP_RSP: the residual count when the under-run flag is set; an over-run flag fails the command; with neither flag and no response or sense length valid the command is a hard error ("FCP_RSP_STATUS 0"); otherwise 0. It then asks the adapter-support routine for its own count and, **only when that count is non-zero and differs from `sr_resid`**, prints `cmd 0x%x - residual mismatch %d/%d` (FCP_RSP residual, then adapter count; compare at 0x5518) and fails the request as a hard error with the whole buffer untransferred. A block that yields 0 therefore never mismatches. Established.
- **Where the block is.** 16 bytes at offset 0x80 of the per-command response area (the FCP_RSP buffer). Layout, in memory order: bytes 0 to 7 a 64-bit little-endian bus address (next SG page); bytes 8 to 10 the residual of the current segment, 24-bit little-endian; byte 11 reserved; byte 12 the high nibble is the current SG index (low nibble unused). The routine clears the 16 bytes after use. Established.
- **No byte swapping.** The driver's control-structure swap routine (`fc_swapctl`, `fcadp.o` 0x780) is an empty routine in the
  IP27, IP30 and IP35 builds of both 6.5.22 and 6.5.30, so memory holds the chip's little-endian image as written; a model writes
  the block exactly in the layout above, with no 8-byte reversal. Established.
- **The computation.** (1) residual = the 24-bit value at +8. (2) If the 8-byte pointer at +0 is **zero**, that is the answer. (3) If it is non-zero it is **dereferenced as an SG-list position**: `d = (pointer - 128 - bus address of the command's SG array) / 16 + index - 1` is the current descriptor's number in the SG array. If that descriptor's last-element flag (descriptor byte 11, the top byte of its length word) is clear, the routine adds the 24-bit length (descriptor bytes 8 to 10) of **every following descriptor, up to and including the one whose flag is set**. Descriptors are 16 bytes: 8-byte bus address, 32-bit length whose top byte is the last-element flag, 4 reserved. (4) The sum is returned. So it does dereference the pointer and sum descriptor lengths when the pointer is non-zero; it never sums anything when the pointer is zero. Established. That the pointer is the bus address of the SG page after the one the sequencer was reading (list base plus 128 times the page number, since the routine subtracts 128 from it) is Inferred from the arithmetic; real hardware's value in flat mode is Unknown (settled by a bus capture or a chip document).
- **Flat and list mode.** A single-page buffer uses the embedded address and length in the command block (`sg_cache_ptr` 0x8) and there is no SG array; a multi-page buffer builds an array of 16-byte descriptors, sets the last-element flag on the final one, and points the command at it (`sg_cache_ptr` 0xb). In flat mode the routine is still handed the command's (unused) SG-array buffer as its base, so a non-zero pointer sends it reading unrelated memory: a pointer to the data buffer yields garbage sums, and one with its halves reversed a wild address. Established.
- **What to put in the block for a 16-of-2056 short transfer in flat mode:** pointer 0, bytes 8 to 10 = the untransferred count 2040 (`f8 07 00`), the index nibble 0 (ignored when the pointer is zero). Then the adapter count equals the FCP_RSP residual 2040 and no mismatch is printed. For list mode: the residual of the descriptor being transferred when the transfer stopped, the pointer and index naming that descriptor as above, and later descriptors summing to the rest. Established for what the driver accepts; what a real chip writes is Unknown.

## Behaviour checklist

The hardware rows point at the chip's datasheet; this page adds what the IRIX side depends on.

| Section | Answer |
|---|---|
| register map | [Chip host register map](https://github.com/jamesbraid/chips/blob/main/devices/xio_fc/README.md#chip-host-register-map-primary-window-bar-0) |
| reset values | Unknown: the chip's power-on register values; the driver reads none before writing; would be settled by an AIC-1160 data book ([datasheet](https://github.com/jamesbraid/chips/blob/main/devices/xio_fc/README.md#behaviour-checklist)) |
| bring-up sequence | [What binds the board](#what-binds-the-board) and [order of events at attach](https://github.com/jamesbraid/chips/blob/main/devices/xio_fc/README.md#order-of-events-at-attach-and-on-a-lip) |
| interrupts | [Interrupt status and status block](https://github.com/jamesbraid/chips/blob/main/devices/xio_fc/README.md#interrupt-status-register-0x24-and-the-host-status-block) |
| DMA and descriptor formats | [Residual-info block](#residual-info-block-and-the-untransferred-count-xt-fc-2p-fcadp) and [scatter-gather descriptors](https://github.com/jamesbraid/chips/blob/main/devices/xio_fc/README.md#scatter-gather-descriptor-format) |
| byte order | [Residual-info block](#residual-info-block-and-the-untransferred-count-xt-fc-2p-fcadp) |
| error behaviour | [Attach failure codes](https://github.com/jamesbraid/chips/blob/main/devices/xio_fc/README.md#attach-failure-codes) and [Residual-info block](#residual-info-block-and-the-untransferred-count-xt-fc-2p-fcadp) |
| timing and ordering | [Posting and the command doorbell](https://github.com/jamesbraid/chips/blob/main/devices/xio_fc/README.md#posting-producer-index-and-command-doorbell) |
| revision differences | [What `hinv` prints](#what-hinv-prints); the driver prints the revision and no behaviour that depends on it is known |
| software expectations | [What binds the board](#what-binds-the-board), [Hardware graph](#hardware-graph) and [Kernel configuration](#kernel-configuration) |
| pixel formats and arithmetic | Not applicable: a Fibre Channel adapter carries no pixel data |
| algorithms | [Residual-info block](#residual-info-block-and-the-untransferred-count-xt-fc-2p-fcadp) and [loop discovery](https://github.com/jamesbraid/chips/blob/main/devices/xio_fc/README.md#lip-and-loop-discovery) |
| errata and driver workarounds | [Firmware-placed BAR 0 and the 6.5.21 reserve defect](https://github.com/jamesbraid/chips/blob/main/devices/xio_fc/README.md#firmware-placed-bar-0-and-the-6521-reserve-defect) |
| board wiring | [What binds the board](#what-binds-the-board) (two chips on Bridge slots 0 and 1) |

Checklist: complete

## Cold read

Last read at 60f23a3479f1 on 2026-12-28: 6 gaps fixed, 5 hardware-only, 2 model approximations listed below.

Hardware-only gaps: the chip's power-on register values; what a real chip writes in the residual block's pointer; the Octane
graph path (a listing from a real machine); the controller on the optical `-B` boards; which board an Octane2 takes.

- The QEMU board gives its Bridge no board name, so its label has no `FIBRE_CHANNEL`: the driver does not raise PCI priority,
  and the Origin 2000 graph path cannot read `fibre_channel`.
- The model's PCI revision defaults to 2; chip behaviour does not vary with it.

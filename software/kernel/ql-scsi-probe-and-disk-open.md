# QLogic SCSI (`ql`, ISP1040/1020) bus scan, and what a disk open sends afterwards

Names for this page: `ql`, QLogic ISP1020 and ISP1040, QL1040B (the `hinv` name), `QLISP1040` (the PROM's name),
`qlattach`, `ql_probe_bus`, `qlinfo`, `dksc`, `dkscopen`, SCSI bus probe, INQUIRY, SCSI completion status 0x15
(data underrun), "HARD ERROR: completion status", "Unknown device name .../target/1/lun/0/disk/partition/0/block",
TEST UNIT READY, MODE SENSE, READ CAPACITY. Read in IRIX 6.5.7 source and in `unix.IP27` 6.5.30
(`qlattach` 0xc0000000000cb36c, `qlinfo` 0xc0000000000ca560, `qlalloc` 0xc0000000000cac30, `qlcommand`
0xc0000000000ca528, `scsi_device_update` 0xc0000000000c4774, `scsi_disk_update` 0xc0000000000c45cc,
`dk_base_namespace_add` 0xc0000000000c2590, `dkscopen` 0xc0000000000bcee4, `dk_getblksz` 0xc0000000000c1094). The
6.5.22 `unix.IP27` has the same `qlinfo` logic at 0xc0000000000d5fd8. Emulator behaviour mentioned is model behaviour
only.

This page is the target side of the driver: what it puts on the bus and what it needs back. The adapter's
registers, mailboxes, rings and completion codes are on the
[ISP1040 page in chips](https://github.com/jamesbraid/chips/blob/main/devices/isp1040/README.md).

## Before the scan

Established (6.5.7 source). `qlattach` resets the chip, downloads the RISC firmware and then sets the adapter up. On
the IP27 and IP35 builds that includes a SCSI bus reset (mailbox `0x18`); the IP30 build does not reset the bus. A
`ql_bus_reset_on_boot` tunable of +1 or -1 overrides either. The initiator ID defaults to 0, not 7 (IRIX uses 7 only
on Everest), and can be changed by the `ql_hostid` device-admin setting or the `qlhostid` boot argument. Before the
scan the driver programs a selection timeout of 250 (milliseconds) and a retry count of 0.

Established (SCSI-2, ANSI X3.131). A target reports a unit attention after a bus reset, but not to INQUIRY, so the
scan does not see it. A later command does, and `dksc` retries it.

## What enumeration sends (one command per target and LUN)

- Established (6.5.7 source, 6.5.30 and 6.5.22 binaries): `qlattach` calls `ql_probe_bus`. For each target other than
  the initiator it creates the device vertex and calls `qlinfo`, which sends exactly one INQUIRY: CDB
  `12 <lun<<5> 00 00 40 00` (allocation length 64, 6-byte CDB), 1000-tick (10 s) timeout, a 64-byte buffer. Retries:
  twice more on attention or command-timeout status, up to eight times with a 50-tick delay on SCSI status BUSY. If
  `qlinfo` returns nothing the target's vertices are removed; otherwise LUNs 1 to 7 are probed the same way when the
  controller is set to probe all LUNs, which the IP27 and IP30 builds are.
- The 6.5.7 source always puts the LUN in byte 1. The 6.5.30 binary does so only when a per-LUN field is below 3
  (0xc0000000000ca758). Inferred: that field reads zero, so the bits are sent, because the record is allocated zeroed
  and no store to it was found in the 6.5.30 IP27 `ql` code.
- Established: no TEST UNIT READY, MODE SENSE, READ or READ CAPACITY is sent during the scan.
- Established: an INQUIRY is accepted only if the command completes with host status good and SCSI status GOOD. The
  interrupt handler maps completion code 0x0000 (complete) and 0x0015 (data underrun) both to good, passing the
  residual count back, so a short 36-byte INQUIRY answer is fine. Code 0x0001 (incomplete) with the timeout status
  flag (0x0040) and without the "got target" state flag (0x0200) is a selection timeout: the command fails as a
  timeout, and the console message is suppressed during a bus scan. An absent target must be answered this way. Any
  other incomplete completion prints "HARD ERROR: completion status ..." and fails the command; reset or abort codes
  become attention (retried).

## What IRIX does with the answer

- Established (6.5.7 source and 6.5.30 binary): a byte 0 with bits 7-6 equal to 01 ("supported but not connected",
  or the 0x7f a target returns for a LUN it lacks) is rejected unless the multipath failover code claims the device.
- Established (6.5.30 binary only; not in the 6.5.7 source): `qlinfo` also rejects a response whose byte 0 and byte 4
  (additional length) are both zero, so a good completion carrying a zero-filled buffer is treated as no device.
- Established (source and binary): `scsi_device_update` ignores a LUN above 0 if the device fails the multi-LUN test
  (vendor byte 8 is zero, or the identity is in the exception table). It also returns without creating anything, and
  removes any earlier disk inventory entry, when byte 0 has bit 5 or 6 set and bit 7 clear.
- Established: device type 0 (disk), 5 (CD-ROM) and 7 (optical) end in `scsi_disk_update`, which calls
  `dk_base_namespace_add` and creates `.../target/N/lun/0/disk/partition/N/block` at once. The partition nodes exist
  even if the disk is dead. Tape (type 1) goes to the tape path.
- Established (source): a type 0 device whose identification matches the CD-ROM string table is treated as a CD-ROM.
  A removable type 0 device (byte 1 bit 7) whose identity is in the floppy table goes to the floppy driver and gets
  the disk namespace only if it is also in the dual-driver table; other removable disks take the disk path. A
  third-party driver registered for the identity takes the device instead of `dksc`.
- Established: byte 7 sets the negotiation flags (0x20 wide, 0x10 synchronous, 0x02 command queueing). Synchronous
  negotiation is not requested for CD-ROMs unless forced. ISP1040 revisions up to 1040A get neither disconnect nor
  tagged queueing.
- Console symptom: "Unknown device name <path>/target/1/lun/0/disk/partition/0/block" means the disk vertex was never
  created, so either `qlinfo` returned nothing (command failed, or zero-filled or qualifier-rejected data) or
  `scsi_device_update` ignored the device.

## What a first open sends (`dkscopen`)

Established (6.5.7 source; the MODE SENSE length and timeout checked in the 6.5.30 binary). Each command below has
a 60 s timeout except the INQUIRYs.

1. INQUIRY, as in the scan. `dkscopen` asks the driver for the device data (`qlinfo`), and then, if no partition of
   the disk is open yet, allocates the device (`qlalloc`), which calls `qlinfo` again. So a first open sends two
   INQUIRYs and a later open one. Only disk, WORM, CD-ROM and optical types continue.
2. TEST UNIT READY (`00 00 00 00 00 00`).
3. On the first open, or for removable media, MODE SENSE(6) `1a 00 3f 00 fe 00`: all pages, current values. The block
   size is bytes 5-7 of the block descriptor, else bytes-per-sector from the format page, else 512. A failed MODE SENSE
   also means 512. The write-protect bit is recorded.
4. READ(10) of block 0, one block, for the [volume header](../../formats/volhdr/README.md).
5. READ CAPACITY(10) if that read succeeded, whether or not the block is a valid header. It returns 8 bytes, of which
   the driver takes the last block address and adds one. A valid header
   (right magic and checksum) has its partitions clamped to the capacity and replaces the partition vertices.
6. If the header enables command tag queueing and the adapter supports it, MODE SENSE for page 0x0a.

The open fails with EIO if TEST UNIT READY fails after retries, and with ENXIO if the header is valid and the opened
partition has no blocks. A bad or unreadable header does not fail the open. These commands are sent on the open of the
node, not during enumeration. The miniroot's use is described in
[the miniroot page](../userland/miniroot-and-network-install.md#what-the-miniroot-sees-of-its-disks).

## Timeouts and retries

Established (6.5.7 source). `dksc` never sends REQUEST SENSE: sense data must arrive in the adapter's status entry. A
CHECK CONDITION without it is logged as "request sense failed" and retried.

| Answer | What `dksc` does |
|---|---|
| Unit attention | Retries without logging sense, up to about 15 times |
| Medium, hardware, aborted-command or deferred error; host timeout, hard error or parity | Retries, counting 4 per try against a limit of 15 |
| Not ready, additional code 04/00 or 04/02 | Sends START STOP UNIT `1b 00 00 00 01 00` (240 s), then retries |
| Not ready, 04/01 (spinning up), or status BUSY | Retries after 1, 2, 4, 8, then 16 s, up to 16 times |
| Not ready with any other code (an empty CD drive) | Fails at once |

## Byte order

Established (6.5.7 source). The driver reads INQUIRY, MODE SENSE and volume header bytes at their SCSI offsets, so data
buffers must arrive in bus order in memory. It byte-swaps the status entry, including the sense bytes, itself. How the
Bridge and the adapter are set up to give that is on the
[chips ISP1040 page](https://github.com/jamesbraid/chips/blob/main/devices/isp1040/README.md#byte-order-in-host-memory).

## What differs between machines

- Established (6.5.7 source and `unix.IP30` 6.5.30, `qlattach` 0xa80000002009c968): the IP30 kernel probes only
  targets 0 to 3 on the first `ql` channel it attaches, and 0 to 15 on the others. A disk at ID 4 or higher there is
  not seen. Other builds probe 16 targets.
- Established (6.5.7 source): on an Origin 200 (SN00), a channel in PCI slot 1 that is not an MSCSI board and has
  either bit 2 or bit 3 of its GPIO data register set is treated as narrow and probes targets 0 to 7.
- Established (6.5.7 source): an MSCSI board is recognised from its part number. The channel 0 in the first XIO slot
  first drives the GPIO outputs to select the external connector and scans; only if no disk answers does it select
  the internal connector and scan again. Other MSCSI channels select the external connector.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | Not applicable: this page is the driver's bus traffic; registers are on the chips ISP1040 page |
| reset values | Not applicable: register reset values are on the chips ISP1040 page; the driver's post-reset settings are [Before the scan](#before-the-scan) |
| bring-up sequence | [Before the scan](#before-the-scan) |
| interrupts | Not applicable: completion interrupts are on the chips ISP1040 page |
| DMA and descriptor formats | Not applicable: ring entries and DMA are on the chips ISP1040 page |
| byte order | [Byte order](#byte-order) |
| error behaviour | [Timeouts and retries](#timeouts-and-retries) |
| timing and ordering | [What a first open sends (`dkscopen`)](#what-a-first-open-sends-dkscopen) |
| revision differences | [What differs between machines](#what-differs-between-machines) |
| software expectations | [What enumeration sends](#what-enumeration-sends-one-command-per-target-and-lun) |
| errata and driver workarounds | [What IRIX does with the answer](#what-irix-does-with-the-answer) |
| board wiring | [What differs between machines](#what-differs-between-machines) |

Not applicable (algorithms, pixel formats and arithmetic): a disk open computes nothing device-specific and carries no
pixel data.

Checklist: complete

## Cold read

Last read at 60f23a3479f1 on 2026-12-28: 7 gaps fixed, 1 hardware-only, 2 model approximations listed below. Read
against QEMU `sgi-origami` at d9d70dba130c. The hardware-only gap is what a real adapter puts in the state and status
flags of a selection timeout; what IRIX needs there is established above.

- The model's SCSI bus has no tagged queueing, so its disks answer INQUIRY byte 7 as 0x10. IRIX never negotiates wide
  transfers or queues commands to them, and never sends the queue-page MODE SENSE.
- The model keeps the GPIO registers IRIX uses as plain storage. The MSCSI connector selection steers nothing, so both
  scans see the same devices, and the Origin 200 narrow rule never applies.

# IP35: what the gigabit Ethernet driver (`tg`) expects of its controller at attach and open

Scope. IRIX 6.5.30 `usr/cpu/sysgen/IP35boot/if_tg.o` (relocatable, n64, symbols present), read routine by routine with
the host-side fact tool. Offsets are offsets in that object. The 6.5.22 object was not read. Register names are the
public Linux `tg3` names for the offsets the code reaches. Labels follow [AGENTS.md](../../AGENTS.md): established, inferred, unknown.

The Origin 200 / 2000 build of the same driver is read in [the IP27 tg page](ip27-tg-driver.md); which kernel classes link which
NIC driver is in [network adapter drivers by platform](network-adapter-drivers-by-platform.md).

Also searched as: `if_tg`, `tg0`, Tigon3, BCM570x, BCM5700 family, BCM5701, BCM5704, `tg3`, `bge`, `if_tgattach`,
`tg_reset_card`, `tg_init_card`, PCI `14e4:1645`, Origin 350 and Tezro IO9 Ethernet.

## Which controllers it accepts

- Established: `if_tgattach` (0x9110, 1480 bytes) reads four configuration halfwords through `tg_pci_cfg_rd`
  (offsets 2, 0, 0x2e, 0x2c, in the driver's big-endian view, where the halfword at +2 is the vendor id and the one at
  +0 the device id) and walks the five rows of the table `tg_devids` (`.data` +0x170, 16 bytes a row, loop at 0x91bc
  to 0x91f4). A row is vendor, device, subsystem vendor, subsystem device, then eight flag bytes. Attach copies the
  row into its record; the first flag byte selects the fibre PHY code (row `0x8012` and `0x8014`), and the copper PHY
  routine reads the next two for the LED mode (established, record bytes +61, +41 and +42; their effect is described in
  [the BCM5701 page](https://github.com/jamesbraid/chips/blob/main/devices/bcm5701/README.md#identity)). The rows:

  | vendor | device | subsystem vendor | subsystem device | flag halfwords |
  |---|---|---|---|---|
  | 0x14e4 | 0x1645 | 0x10a9 | 0x8010 | 0x0001 0x0100 0 0 |
  | 0x14e4 | 0x1645 | 0x10a9 | 0x8011 | 0x0001 0x0100 0 0 |
  | 0x14e4 | 0x1645 | 0x10a9 | 0x8012 | 0x0100 0 0 0 |
  | 0x14e4 | 0x1648 | 0x10a9 | 0x8013 | 0x0001 0 0 0 |
  | 0x14e4 | 0x16a8 | 0x10a9 | 0x8014 | 0x0100 0 0 0 |

  No row matches means no interface (the loop falls to 0x9494). SGI subsystem devices `0x8015` and `0x8016` are turned
  away with "tg found Kasenna personality card" (0x9504 to 0x9518). The subsystem pair is therefore mandatory: a controller
  with Broadcom's own ids and no SGI subsystem pair is refused. Unknown: which of the three 0x1645 rows a Tezro's
  controller carries; a configuration dump of a real board's function 0 offsets 0x2c to 0x2f would settle it.

  The match table is in `formats/tg/format.toml`. Re-read from `if_tg.o` (sha256 `0dec82e929558ac27fa2a9fdc826db90f6dabd4142fa07dd8a7bc95233d92bce`)
  `.data` +0x170: five 16-byte rows with the values above (the `tg_devids` symbol is 80 bytes); the loop compares the four halfwords at
  row +0, +2, +4 and +6 (loads at 0x91c4 to 0x91f0).

## What attach does

- Established: maps a 64 KiB window (`pciio_pio_addr` with size 0x10000, 0x9288), reads configuration dwords 0x68
  and 0x70 (0x92bc, 0x92d4) into the record (the high half of 0x68 is kept as a halfword at record +0x38), allocates
  interrupt line A (line B only when `pciio_info_function_get` returns 1, `movn` at 0x9348), allocates a DMA map, resets
  the card with `tg_reset_card` (0x93a0), then `tg_alloctg`, `device_inventory_add` and finally `tg_read_vpd`
  (0x9484, after `tg_reset_info`).
- Established: for the device ids 5701 (0x1645) and 3 (the halfword at record +0x22) the byte at record +0x3f is set to
  0 without reading BAR + 0x7014 (0x95e8, 0x95ec). For every other id the driver reads the word at BAR + 0x7014
  (NVRAM_CFG1) and keeps its low byte there (0x93dc, 0x93e0). So a 5701 never consults NVRAM_CFG1; no strapping read
  through that register matters for it. Inferred: bit 0 of that byte selects the flash or NVRAM interface in
  `tg_read_eeprom` over the serial-EEPROM registers (see below).
- Established: for ids 5704 (0x1648) and 5800 (0x16a8) the DMA flag word at record +0x7c depends on bit 2 of the
  configuration dword at 0x70 (PCI state) and on the function number (0x95b0 to 0x95e4). For the 5701 the flag word is
  the constant 0x2000000 (0x9380) and the PCI state dword is read but not used in attach.

## Reset

Offsets here are PCI configuration offsets. `tg_pci_cfg_rd` (0x8c88) and `tg_pci_cfg_wr` (0x8cc8) flip the low
address bits of byte and halfword accesses, so the addresses written in the code differ: byte `0xf` in the code is the
cache line size at `0x0c`, byte `0xe` the latency timer at `0x0d`, halfword `0x2e` the subsystem vendor id at `0x2c`,
halfword `0x40` the PCI-X command register at `0x42` and halfword `0x6` the command register at `0x04`.

Established: `tg_reset_card` (0x9f08, 1592 bytes) runs at attach and again on every interface init, in this order.

1. Writes `0xbb` to misc host control (`0x68`), keeping `0xba` as the driver's copy.
2. Saves the cache line size (32 if it reads zero), latency timer (48 if zero), subsystem vendor id and PCI-X command.
3. Writes GRC_MISC_CFG (BAR `0x6804`) with bit 0 set (core reset), waits 100 us, writes `0x68` back as `0xba`, sets
   memory-space and bus-master in the command register if either is clear, and waits 400 us.
4. If bit 0 of `0x6804` is still set, prints "TG3_GLOBAL_RESET bit did not clear" and returns -1.
5. Writes the saved PCI-X command with bit 1 (relaxed ordering) cleared, sets bit 1 of MEMARB_MODE (BAR `0x4000`) and
   writes `0xba` to `0x68`.
6. Sets the four DMA swap bits (`0x36`) in GRC_MODE (BAR `0x6800`) for a 5704 or 5800 in conventional PCI mode, and
   clears them otherwise.
7. Writes `0x4b657654` to NIC memory `0xb50` (BAR `0x8b50`), the public firmware mailbox.
8. Waits up to 750 passes of 1 ms. Each pass reads the progress register (BAR `0x5034`); a value that differs from the
   last one seen (starting at `0xffffffff`) must be 1, 5, `0x15` or `0x1d`, else it prints "Firmware load failed.
   Progress code=0x%x" and fails. Then it reads the mailbox; `0xb49a89ab` (the complement) ends the wait. A timeout
   prints "Firmware did not initialize".
9. On success writes 0 to MAC_MODE (BAR `0x400`) and restores the cache line size, latency timer and subsystem vendor
   id.

A failed reset makes `if_tgattach` print "resetcard failed rc=%d" and detach (0x969c), so there is no interface; a
failed reset at interface init leaves the interface down.

## Vital product data (every attach)

- Established: `tg_read_vpd` (0x0, 756 bytes) reads 256 bytes of VPD through the controller's PCI VPD capability, using
  the alias of configuration space at the start of the BAR: it stores an address (0 to 252 in steps of 4) as a halfword
  at BAR + 0x50, polls bit 15 of that halfword with a 100 microsecond delay and at most 1000 tries (0x98 to 0xb8), then
  reads the dword at BAR + 0x54 (the same routine in the 6.5.30 IP27 kernel is at 0xc0000000000cf9a0, its `us_delay(100)` call returns to 0xc0000000000cfa50; see [the `us_delay` body](idle-and-wait-loops.md#us_delay-body-on-6530-ip27-and-a-cpu-parked-at-0xc000000000047c8c)). It then parses a resource whose tag has low seven bits 0x10 (the public read-only data tag 0x90) for the keywords PN, EC, SN, MN and RV
  (compared with `strcmp` at 0x200 to 0x250), copying fields of up to 15, 29 and 15 bytes (0x27c to 0x2ac). A poll that
  runs out its tries moves on to the next address; nothing aborts the attach.
- Inferred arithmetic, not measured: with a controller whose bit 15 never sets, the 64 addresses cost up to
  64 x 1000 x 100 microseconds, about 6.4 seconds of delay, at every attach.
- Unknown: the VPD contents of a real board. A dump of the 256 bytes would settle it.

## Open, interface init and bring-up order

Established: `tg_open` (0x9840) does not initialise the hardware. It loads the configured options, reads the station
address from BAR `0x410` (attach has already reset the chip), registers the hardware-inventory string and calls
`ether_attach`. The hardware comes up later through `tg_init` (0x889c): interface state 0 goes to 1, `tg_reset_card`,
Bridge read-buffer allocation (`pcibr_rrb_alloc`), free and zero the driver's DMA block, `tg_init_card` (0xaa2c), fill
the receive rings, state 2 and a 1-second watchdog. A later flag change on an interface that is already up only
rewrites the promiscuous bit and the multicast table.

`tg_init_card` writes, in order (established; "BM" is the buffer manager):

| Step | Writes |
|---|---|
| clear memory | statistics block in NIC memory `0x300` to `0xaff` (BAR `0x8300`), the 80-byte host status block |
| PCI | config `0x6c` DMA read/write control, `0x76..` value by part and bus mode |
| GRC | BAR `0x6800` gains `0x00020000`, `0x10000000`, `0x00010000`; `0x6804` low byte becomes `0x84` |
| BM and pools | `0x4408` = `0x8000`, `0x440c` = `0x18000` (`0x10000` on a 5704 or 5800), `0x442c` = `0x4430` = `0x2000`, watermarks at `0x4410` to `0x4418` (128, 32, 160 by default), `0x504`, `0x4434`, `0x4438` |
| BM start | `0x4400` gains bits 1 and 2; poll until bit 1 reads clear, 10 tries of 1 ms, else fail |
| flow-through queues | `0x5c00` = all ones, then 0 |
| receive rings | standard at `0x2450` (flags `0x05ee0000`, NIC address `0x6000`), jumbo at `0x2440` (flags 0 if MTU above 1500, else 2; NIC address `0x7000`), mini at `0x2460` disabled |
| replenish | `0x2c18` = `0x2c1c` = 4 |
| send and return rings | 16 control blocks each at NIC memory `0x100` and `0x200`, all disabled but ring 0: send 512 entries, NIC address `0x4000`; receive return 2048 entries; producer mailboxes zeroed |
| MAC | station address into the four slots at `0x410`, `0x438` = sum of the address bytes, `0x43c` = 1518 or 9018, `0x464` = `0x2620`, `0x500` = 8, rules `0x480` to `0x4fc` zeroed, `0x2010`/`0x2014`/`0x2018` = `0x109`/1/`0x3fffff`, `0xc08` = 3, `0xc0c` = `0xffffff` |
| coalescing | see below |
| engines | `0x3000` = 6, `0x2000` = 2, `0x3400` = 2, MAC_MODE = `0x00e00000` then `\|= 0xd800`, `0x6808 \|= 0x9008`, `0x204` = 0, `0x6400` = 2, `0x4c00` = `0x4800` = `0x3fe`, `0x2800` = 6, `0x3800` = `0x1000` = 2, `0x1c00` = `0x2c00` = 6, `0x2400` = `0x12`, `0xc00` = 2, `0x1800` = `0x1400` = 6, TX_MODE (`0x45c`) = 2, RX_MODE (`0x468`) = 2, `0x454` = `0xc0000`, `0x40c` = 0, `0x450` = 1, then `0x468` = 1, 10 us, 2 |
| link and filters | PHY init, promiscuous bit, multicast table, optional receive rules `0x480` = `0xc2000000`, `0x488` = `0x86000004` with masks all ones, interrupt enable |

The four failures that stop `tg_init_card` are the BM poll ("TG3_BM_ENA bit did not clear"), the coalescing clear
("Host Coalescing Mode Rgtr did not clear"), and the PHY ("Could not initialize PHY"), plus the reset before it.

## Rings, status block and byte order

Established: descriptors are built with ordinary big-endian stores, no software swaps anywhere on the data path. The
driver writes misc host control `0xba` (word swap on, byte swap off) on every part, and sets the GRC_MODE DMA swap bits
only as in reset step 6. Its DMA flags are `0x02000000` (5701) or, by function, `0x01000000` or `0x02000000`
(5704, 5800), plus `0x1000` on the latter two in conventional PCI; ring and status addresses add `0x50`, the data map
`0x61` (`if_tgattach` 0x95b0 to 0x95e4, `tg_init_card`). Ring sizes and mailboxes:

| Ring | Entries | Mailbox written by the driver |
|---|---|---|
| standard receive | 512 | producer `0x26c` |
| jumbo receive (MTU above 1500) | 256 | producer `0x274` |
| receive return | 2048 | consumer `0x284` |
| send | 512 | producer `0x304` |

The status block is 80 bytes. `tg_intr` reads the status word at `+0` (bit 0 updated, bit 1 link change), standard
consumer `+8`, jumbo consumer `+0x0a`, send consumer `+0x10` and receive return producer `+0x12` (halfwords; 0xbea4 to
0xbf34). The descriptor layouts, the swap group and what reaches guest memory are on the
[BCM5701 page](https://github.com/jamesbraid/chips/blob/main/devices/bcm5701/README.md#descriptors-frame-data-and-the-station-address-in-irix).

## Interrupts

Established: attach connects line A, or line B for PCI function 1. `tg_enable_intrs` (0xb88c) writes misc host control
`0xb8` (unmask), writes 0 to interrupt mailbox `0x204`, and if the status block already has bit 0 set writes bit 2
(set interrupt) of BAR `0x6808`. `tg_disable_intrs` writes `0xba`, then 1 to `0x204`.

`tg_intr` (0xbd18) does nothing unless the interface is up. It tests only the status block, reading no PCI or attention
register: if bit 0 is set it writes 1 to `0x204`, clears bits 0 and 2 in its copy, processes receive, send and link
indices, and loops while bit 0 has been set again, then writes 0 to `0x204` and reads it back. An interrupt with bit 0
clear writes 0 and counts as spurious. The receive consumer mailbox `0x284` is written after receive processing.

## Watchdog, shutdown and errors

- Established: `tg_watchdog` (0x81d8) runs every second while the interface is up. It checks MAC_STATUS for a link
  change (the [IP27 page](ip27-tg-driver.md) describes the re-initialisation). If no interrupt arrived since the last
  tick and the standard (or jumbo) consumer in the status block has caught up with the producer it last posted, it
  refills the ring.
- Established: `tg_shutdown_card` (0x7c18) disables the engines one mode register at a time, clearing the enable bit
  and polling up to 2000 times at 1 us (`tg_clear_and_poll`, 0x7b44); interface reset then runs `tg_reset_card`.
- Established: `tg_intr` ignores the status Error bit and reads no flow-attention or DMA status register. A PHY
  management read that stays busy for 50 ms prints "PHY read timeout" and returns an error (`tg_phy_reg_rd`, 0xa644).

## Multicast and promiscuous mode

Established: `tg_hash_mcast` (0xc81c) runs the reflected CRC-32 (`0xedb88320`, initial value all ones, no final
complement) over the six address bytes and keeps the low seven bits. Bits 6:5 pick the register from `0x470` to
`0x47c`, bits 4:0 the bit (`tg_init_multicast`, 0xa7dc); the all-multicast flag sets all four words. Promiscuous mode
sets bit `0x100` of RX_MODE (`tg_init_promisc`, 0xa744).

## Chip differences and workarounds

Established:

- Device id `0x1645` skips the NVRAM_CFG1 read and leaves the DMA flag word constant; `0x1648` and `0x16a8` get the
  per-function channel and, in conventional PCI, the card and bridge byte swaps.
- Chip ids `0x70xx` and `0x71xx` do not get the 32-byte status block bit.
- Defaults for a zero cache line size or latency timer, and relaxed ordering turned off, as in the reset steps.
- IRIX applies neither of the public drivers' BCM5701 B5 PCI-X workarounds; see
  [the BCM5701 page](https://github.com/jamesbraid/chips/blob/main/devices/bcm5701/README.md#quirks-of-the-b5-in-pci-x).

## Timing

Established: the driver's own limits are 100 us and 400 us around the core reset, 750 ms for the firmware, 10 ms for
the buffer manager, 20 ms for coalescing to stop, 50 ms for a PHY management transaction, 100 ms per VPD word and
500 us for MAC status bit 12 to clear after a link bring-up (`tg_wait_link_settled`, 0x1fdc, called with 500 and
stepping 5 us). The VPD and link waits are not fatal; the others fail the reset, initialisation or PHY access.

## Receive and send coalescing

- Established: `tg_init_card` (0xaff0 to 0xb140 for this part) first waits for HOSTCC_MODE (BAR + 0x3c00) to read zero, 20 tries of
  1 ms (0xaff0 to 0xb018). It zeroes the during-interrupt registers 0x3c18, 0x3c1c, 0x3c20 and 0x3c24 (0xb0a8 to 0xb0bc), writes the
  statistics tick register 0x3c28 as 1,000,000 (0xb118 to 0xb120), and writes HOSTCC_MODE = 0x402 (0xb134 to 0xb138): enable and
  the public "clear ticks on send BD events" bit (0x400); the receive clear-tick bit (0x200) is not set. It then ORs in 0x100 (32-byte
  status block, 0xb14c to 0xb170) unless the record's halfword at +0x38 (configuration dword 0x68 bits 31:16, the chip id, stored by `if_tgattach` at 0x92d8) has a
  high byte of 0x70 or 0x71, so the value left in HOSTCC_MODE for a BCM5701 (chip id 0x0105) is 0x502. `tg_set_coal` (0xb85c to 0xb878) writes the receive tick register 0x3c08
  from record +0xd0, the receive max-frames register 0x3c10 from +0xcc, the send tick register 0x3c0c from +0x150 and the send max-frames
  register 0x3c14 from +0x14c.
- Established: the record byte at +0x3b selects between two ways of filling those words. It is stored once in this object, as zero, at
  0xaadc (every path into that store has zeroed the register it stores, and the record is allocated zeroed), so the path for a byte of 1
  (0xb3a4 to 0xb3fc; initial receive ticks 28, receive max frames 2, adaptive bounds 28 to 896 ticks in record +0xc0 and +0xc4, a first
  step of 14 in +0xa4, and the 0x200 bit ORed into HOSTCC_MODE at 0xb404) never runs here, and neither does the adaptive code in
  `tg_rx_coal_incr` (0xd678 to 0xd71c) and `tg_recv` (0xce44 to 0xceb4) that the same byte gates. That no other object sets the byte is
  inferred, since the record is private to the driver.
- Established: the path that runs (0xb030 to 0xb0a4) takes the four values from record words +0x774, +0x75c, +0x77c and +0x764 (receive
  ticks, receive max frames, send ticks, send max frames). This object only reads them. A zero word takes the default: at a standard MTU
  receive 900 microseconds and 130 frames, send 4500 microseconds and 64 frames; with an MTU above 1500, 336, 32, 256 and 32 (0xb370 to
  0xb3a0 and 0xb6c4 to 0xb6dc). A lone frame after a quiet period therefore waits at most 900 microseconds, not 28.
- Inferred: with those settings a frame on an idle ring is reported as soon as its DMA ends, because the controller's tick timer restarts
  only after a status-block update (Broadcom 57XX-PG105-R, printed pages 62 to 63 and 453; see chips
  `docs/questions/ip35-bcm5701-completion-latency.md`).

## Station address and EEPROM

- Established: `tg_get_macaddr` (0xc674, 244 bytes), called from `tg_open` (0x990c), copies 8 bytes from BAR + 0x410
  (the first address-filter entry, high then low) and uses the last 6. The driver does not read an EEPROM for the
  station address. Inferred: the controller's on-chip bootcode loads the address from its configuration memory before the
  driver reads the register.
- Established: `tg_read_eeprom` (0xe024) has one caller, the ioctl handler `tg_ioctl` (0x56f0). It drives the serial
  EEPROM registers (BAR + 0x6838 address, 0x683c data) when bit 0 of the byte at record +0x3f is clear, and the NVRAM
  registers (0x7000 command with 0x198, 0x700c address, 0x7010 data, arbitration at 0x7020) when set. It is not on the
  attach or open path.

## Reset values the driver relies on

Established: before writing, the driver reads and restores the cache line size, latency timer, subsystem vendor id
and PCI-X command, substitutes 32 and 48 for a zero cache line size or latency timer, and needs the station address at
BAR `0x410` once the firmware handshake completes. The progress register may hold anything that stays `0xffffffff` or
is one of 1, 5, `0x15` and `0x1d`. Its other writes are read-modify-writes that keep what is there.

Unknown: what a real part holds in these before the handshake; a read of them on a physical IO9 would settle it.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Open, interface init and bring-up order](#open-interface-init-and-bring-up-order); the full map is Broadcom's 57XX-PG105-R |
| reset values | [Reset values the driver relies on](#reset-values-the-driver-relies-on) |
| bring-up sequence | [Reset](#reset) and [Open, interface init and bring-up order](#open-interface-init-and-bring-up-order) |
| interrupts | [Interrupts](#interrupts) |
| DMA and descriptor formats | [Rings, status block and byte order](#rings-status-block-and-byte-order) |
| byte order | [Rings, status block and byte order](#rings-status-block-and-byte-order) |
| error behaviour | [Watchdog, shutdown and errors](#watchdog-shutdown-and-errors) |
| timing and ordering | [Timing](#timing) and [Receive and send coalescing](#receive-and-send-coalescing) |
| revision differences | [Chip differences and workarounds](#chip-differences-and-workarounds) |
| software expectations | [Which controllers it accepts](#which-controllers-it-accepts) and the rest of this page |
| pixel formats and arithmetic | Not applicable: a network driver moves frames |
| algorithms | [Multicast and promiscuous mode](#multicast-and-promiscuous-mode) |
| errata and driver workarounds | [Chip differences and workarounds](#chip-differences-and-workarounds) |
| board wiring | [Interrupts](#interrupts); the IO9's slot and pin are on [the BCM5701 page](https://github.com/jamesbraid/chips/blob/main/devices/bcm5701/README.md#board-wiring) |

Checklist: complete

## Cold read

Last read at 07755f3 on 2026-12-28: 10 gaps fixed, 3 hardware-only, 8 model approximations listed below.

Hardware-only: which of the three `0x1645` subsystem rows a real board carries; the 256 bytes of VPD; and the values a
real chip shows, and how long it takes, before the firmware handshake completes. Model source read: `hw/net/bcm570x.c`
on `sgi-origami` at `d9d70dba130c`, with its manual page `bcm570x.rst`.

- Progress register `0x5034` always reads `0xffffffff`, which the driver accepts as unchanged.
- Each write to the mailbox at `0xb50` stores the complement at once, with no bootcode delay.
- The buffer manager enable bit reads clear for 8 ms; IRIX waits for clear, so its poll passes on the first read.
- The BAR accepts 32-bit accesses (and narrow reads of the station address) only, and there is no VPD capability, so
  IRIX's halfword write and read at BAR `0x50` are refused; what the guest then sees on the model was not run.
- MAC status bits 3 and 4 are never set, so the watchdog never re-initialises the PHY.
- Subsystem id `0x8010` and PCI revision `0x00` are model choices.
- There is no PCI-X capability by default; the driver's PCI-X command save and restore lands in plain config storage.
- Each received frame is reported 200 us after hand-off.


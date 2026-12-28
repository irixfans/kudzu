# IP27: the gigabit Ethernet driver (`tg`, Broadcom BCM5701 / BCM5704) on Origin 200 and Origin 2000 kernels

Scope. IRIX 6.5.30 `usr/cpu/sysgen/IP27boot/if_tg.o` (sha256 `d1da3409...d75`) and the same code linked into
`unix.IP27` (kernel address = object offset + 0xc0000000000cf9a0). Offsets below are IP27-object offsets; the IP35
object is laid out differently and is read in [the IP35 tg page](ip35-tg-driver.md). Names for this page: `tg`, `if_tg`,
`tg_recv`, `tg_intr`, `tg_init_card`, `tg_reset_card`, Tigon3, BCM570x, BCM5700 family, `bge`/`tg3` (the public
drivers), SGI IRIS Release 2 Gigabit Ethernet, PCI 0x14e4 with device 0x1645, 0x1648 or 0x16a8, `tg_devids`, firmware
progress register 0x5034, mailbox 0xb49a89ab, panic PC 0xc0000000000dc57c, bad address 0xc0000fc000000000.

The controller itself (register names, PHY protocol, errata) is on the chips repository's
[BCM5701](https://github.com/jamesbraid/chips/blob/main/devices/bcm5701/README.md) and
[BCM5704](https://github.com/jamesbraid/chips/blob/main/devices/bcm5704/README.md) pages. This page is what the IP27
build of the driver does. Facts are from 6.5.30 unless a release is named. An emulator run shows model behaviour, not
hardware.

## Which controllers it takes

- Established (6.5.30 and 6.5.22 build trees): `IP27boot` holds `if_tg.o` and `if_eg.o` and `unix.IP27` links both.
  The device table `tg_devids` (.data +0x170, five rows) is byte-identical to the IP35 table: vendor 0x14e4 with device
  0x1645 (three rows), 0x1648 or 0x16a8 (the two BCM5704 ids), subsystem vendor 0x10a9 (SGI), subsystem device 0x8010
  to 0x8014 in row order. The disassembly prints the last two ids in decimal, 5704 and 5800. The BCM5788 (0x169c) is
  not in the table.
- Established: `if_tginit` (0x8e68) registers each distinct vendor and device pair with the PCI layer under the prefix
  `if_tg`. `if_tgattach` (0x910c, kernel 0xc0000000000d8aac) then needs the subsystem pair as well, and prints
  "Ignoring unsupported sub_vendor_id=0x%x sub_device_id=0x%x" for any other card. A stock Broadcom board does not attach.
- Established: the interface is `tg%d`, with a character device at `/hw/net/tg%d`. No firmware is downloaded, unlike
  `eg` ([adapter drivers by platform](network-adapter-drivers-by-platform.md)). The `master.d` entry (prefix `if_tg`,
  depends on `bsd`) is picked by `USE: if_tg` in the generic system file, which has no IP27 variant, so it is in the
  Origin 200 kernel (inferred from the missing variant). Tunables live in `/etc/config/tgconfig.options`; the network
  start-up script runs `tgconfig -s` when that file is not empty. Established from shipped files, not run.

## Where the card sits

- Established (SGI user's guide 007-4571-001): the card goes in an Origin 200 PCI slot, or in an Origin 2000 or Onyx2
  through an XIO PCI adapter. On an Origin 200 the option slots are Bridge devices 5, 6 and 7
  ([slot map](origin200-pci-slots.md)).
- Established: the driver maps a 64 KiB window of the function's memory BAR and allocates one PCI interrupt line, B for
  PCI function 1 and A otherwise (`pciio_info_function_get`, `pciio_intr_alloc`, 0x9310 to 0x9348). It does not pick a
  Bridge input; the PCI layer does ([driver attach and interrupts](ip27-driver-attach-interrupts.md)).

## Station address

- Established: `tg_get_macaddr` (0xc678) `bcopy`s 8 bytes from BAR + 0x410 (address slot 0, high word then low), merges
  a configured override (`(reg & ~mask) | (override & mask)`) and keeps the last six. The IP27 `bcopy`
  (0xc0000000000203a8) sends any copy under 12 bytes through its byte loop, so these are eight single-byte loads of
  0x410 to 0x417.
- Established: neither it, `tg_open` (0x9840) nor `tg_init_card` tests for a zero or all-ones address, which goes to
  `ether_attach` as it is. The driver reads no EEPROM for it. `tg_setmacaddr` (0xc76c) writes the address into all
  four slots from 0x410 with 32-bit stores and `tg_init_card` puts the sum of the six bytes in the transmit back-off
  register 0x438.
- Established: attach also reads 256 bytes of vital product data through BAR + 0x50 and 0x54, polling bit 15 of the
  halfword at 0x50 up to 1000 times at 100 us for each of 64 words. A part that never sets the bit costs about 6.4 s
  and attach carries on ([the same routine on IP35](ip35-tg-driver.md#vital-product-data-every-attach)).

## Reset and the boot-code handshake

`tg_reset_card` (0x9f10):

- Established: writes PCI config 0x68 with 0xbb, saves the cache line size, latency timer, subsystem vendor id and
  PCI-X command halfword, sets bit 0 of GRC_MISC_CFG (BAR + 0x6804), waits 100 us, restores bus master and memory
  space, waits 400 us and fails if bit 0 is still set ("TG3_GLOBAL_RESET bit did not clear"). It writes the saved
  values back (PCI-X relaxed ordering cleared), sets config 0x68 to 0xba, ORs 2 into 0x4000 and sets or clears the DMA
  swap bits ([byte order](#byte-order-and-dma-mappings)). It then writes 0x4b657654 to SRAM 0xb50 (BAR + 0x8b50).
- Established: it then makes up to 750 passes of 1 ms. Each pass reads BAR + 0x5034. A value equal to the last one seen
  (seeded with 0xffffffff) is ignored; a changed value must be 1, 5, 0x15 or 0x1d, else "Firmware load failed.
  Progress code=0x%x" and the reset fails. Each pass then reads SRAM 0xb50, and 0xb49a89ab (the complement of the
  magic) is success. A timeout prints "Firmware did not initialize". So 0xffffffff is accepted only until some other
  value has been seen. Completion is signalled by the mailbox alone.
- Established: after success it writes 0 to MAC_MODE (0x400) and restores the saved config bytes.

## Initialisation order

`tg_init` (0x8898) runs `tg_reset_card`, rebuilds buffers and calls `tg_init_card` (0xaa34 to 0xb76c). A nonzero return
leaves the interface down. In order:

1. PCI config dword 0x6c (DMA read/write control): for device 0x1645, 0x765b0480 on a conventional PCI bus and
   0x764b0080 in PCI-X; for the 0x1648 and 0x16a8 ids, 0x769b0480 and 0x76981280. A configuration word can replace the
   low 24 bits. Then GRC mode (0x6800) gets bits 0x00020000, 0x10000000 and 0x00010000, and GRC_MISC_CFG (0x6804)
   bits 7:1 are cleared and 0x84 ORed in.
2. Buffer manager: pool registers from 0x4408 (base 0x8000; length 0x18000, or 0x10000 on the 5704 ids; DMA pool
   0x442c and 0x4430 both 0x2000), then BUFMGR_MODE (0x4400) `|= 6`, then up to 10 passes of 1 ms until bit 1 reads 0
   ("TG3_BM_ENA bit did not clear"). The FTQ reset (0x5c00 all ones, then 0) follows.
3. Ring control blocks. Standard receive at 0x2450 (address, 0x05ee0000, NIC address 0x6000); jumbo at 0x2440 (NIC
   address 0x7000, flags 0 when the MTU is above 1500, else 2 for disabled); mini at 0x2460 disabled. Send blocks in
   SRAM at BAR + 0x8100 and return blocks at 0x8200, sixteen each, all disabled but ring 0: send 512 entries, NIC
   address 0x4000; return 2048 entries. Standard receive has 512 entries and jumbo 256.
4. `tg_setmacaddr`; MTU register 0x43c = 0x5ee or 0x233a (jumbo); 0x464 = 0x2620; 0x500 = 8 and the receive rules
   from 0x480 cleared; 0x2010 = 0x109, 0x2018 = 0x3fffff, 0x2014 = 1, 0xc0c = 0xffffff, 0xc08 = 3.
5. Host coalescing: HOSTCC_MODE (0x3c00) = 0, up to 20 passes of 1 ms until it reads 0 ("Host Coalescing Mode Rgtr did
   not clear"), `tg_set_coal`, 0x3c18 to 0x3c24 cleared, status block address at 0x3c38 and statistics at 0x3c30,
   0x3c28 = 1000000, 0x3c40 = 0x300, 0x3c44 = 0xb00, HOSTCC_MODE = 0x402, plus 0x200 in adaptive mode and 0x100 unless
   the chip id high byte is 0x70 or 0x71.
6. Enables: 0x3000 = 6, 0x2000 = 2, 0x3400 = 2, MAC_MODE (0x400) = 0x00e00000 then `|= 0xd800`, 0x6808 `|= 0x9008`,
   0x204 = 0, 0x6400 = 2, 0x4c00 and 0x4800 = 0x3fe, 0x2800 = 6, 0x3800 = 2, 0x1000 = 2, 0x1c00 and 0x2c00 = 6,
   0x2400 = 0x12, 0xc00 = 2, 0x1800 and 0x1400 = 6, 0x45c = 2, 0x468 = 2, 0x454 = 0xc0000, 0x40c = 0, 0x450 = 1.
7. 10 us, then 0x468 written 1 and 2; the PHY link mode word (record +72) set to 1; `tg_init_phy` (failure prints
   "Could not initialize PHY; rc=%d"); `tg_init_promisc`, `tg_init_multicast`, `tg_enable_intrs`.

Coalescing values (established): at an MTU of 1500 or less the mode byte comes from the driver's configuration, and
jumbo forces fixed mode. Fixed mode with no overrides uses receive 900 us and 130 frames and send 4500 us and 64
frames, or 336 us, 32, 256 us and 32 with a large MTU. The adaptive mode and the shipped default are on
[the BCM5701 page](https://github.com/jamesbraid/chips/blob/main/devices/bcm5701/README.md#what-irixs-driver-programs).

## PHY and link state

- Established: PHY access is MI communication (0x44c) with PHY address 1, read command 0x28200000 and write
  0x24200000 plus the register, busy bit 29 polled up to 50 times at 1 ms. Auto-poll (0x454 bit 4) is cleared around
  each access.
- Established: copper bring-up (`tg_init_copper_phy`, 0x20e4) writes 0x408 = 0, MAC status (0x404) = 0x18, sets
  0x458 bit 0, writes PHY 0x18 = 2, reads PHY 0x1a twice (values ignored), writes 0x1b = 0xffff, sets or clears bit 1
  of PHY 0x10 from the id-table row, then negotiates (`tg_init_copper_link`; 0x19 bit 15 polled every 10 us for up to
  500 ms). MAC_MODE gets the port and duplex bits, `tg_wait_link_settled` then rewrites 0x404 = 0x18 every 5 us for up
  to 500 us until bit 12 reads 0, and its result is ignored. The speed and duplex decode is on
  [the BCM5701 page](https://github.com/jamesbraid/chips/blob/main/devices/bcm5701/README.md#what-the-irix-driver-needs-from-the-phy).
- Established: the MAC event enable (0x408 = 0x1000) and mode bit 26 (0x6800) are written only when the link mode word
  is 0. `tg_init_card` sets it to 1, so the driver enables no link interrupt.
- Established: the watchdog (`tg_watchdog`, 0x81d8) calls `tg_link_state_changed` (0xc88), which in mode 1 reads 0x404,
  keeps bits 0x18 (sync and configuration changed) and writes 0x18 back. A nonzero result on a copper card calls
  `tg_init_phy` again, unless the byte that the ignore-link-change ioctl sets is nonzero; a fibre card only updates
  its link. A model that leaves bit 3 or 4 set after the write re-initialises the PHY every watchdog tick (once a
  second in an emulator run).
- Established: on a tick with no interrupt activity since the last one, the watchdog reads the flow attention register
  0x3c48. Nonzero prints "ERROR: flow_attn=0x%x" and stops the interface. On a tick with activity it refills an empty
  receive ring instead.

## Interrupts

- Established: `tg_intr` (0xbd1c) does nothing unless the interface is running and status word bit 0 (updated) is set.
  It writes 1 to mailbox 0x204, clears bits 0 and 2 of the host copy, handles the receive return ring, the standard and
  jumbo consumers and the send consumer, repeats while bit 0 is set again, then writes 0 to 0x204 and reads it back.
  It never reads PCISTATE and never uses tagged status.
- Established: `tg_enable_intrs` (0xb890) clears config 0x68 bit 1, writes 0x204 = 0 and, if status bit 0 is already
  set, ORs 4 (set interrupt) into 0x6808. `tg_disable_intrs` (0xb950) sets config 0x68 bit 1 and writes 0x204 = 1.

## Descriptors and the status block

All established; fields are big-endian, as the CPU stores them.

| Structure | Layout |
|---|---|
| send descriptor, 16 bytes | +0 64-bit bus address, +8 length, +10 flags (0x4 end of packet), +12 zero; +14 is never written |
| posted receive buffer, 32 bytes | +0 64-bit bus address, +8 ring index, +10 length, +14 flags (0 standard, 0x20 jumbo), +28 opaque |
| return descriptor, 32 bytes | +0 address, +8 ring index, +10 length, +14 flags (0x4 end, 0x20 jumbo, 0x400 error, 0x2000 transport checksum good), +18 TCP or UDP checksum |
| status block | +0 status word, +8 standard ring consumer, +0xa jumbo consumer, +0x10 send consumer, +0x12 receive return producer |

`tg_recv` (0xc9ac) takes each return descriptor's ring index, loads the mbuf pointer from that ring's table, clears the
slot and reads the mbuf's data offset at mbuf + 8 (object 0xcbdc, kernel 0xc0000000000dc57c). A fault there with a bad
address such as 0xc0000fc000000000 means the index named a slot that held no posted mbuf: the return producer or the
descriptor was wrong. The new return consumer goes to mailbox 0x284.

With the receive checksum option on, an unfragmented TCP or UDP frame is marked verified only when flag 0x2000 is set
and the halfword at +18 reads 0xffff.

The driver rings the send ring by writing the producer index to mailbox 0x304, and posts receive buffers through
0x26c (standard) and 0x274 (jumbo). The checksum bits of the send flags are PG105's
([send descriptor flags](https://github.com/jamesbraid/chips/blob/main/devices/bcm5701/README.md#send-descriptor-flags)).

## Byte order and DMA mappings

- Established: PCI config 0x68 is 0xba (endian word swap on, byte swap off). The mode register swap bits (0x36) are
  cleared for device 0x1645, and for the 0x1648 and 0x16a8 ids in PCI-X; those two ids set all four on a conventional
  PCI bus (config 0x70 bit 2). There is no software byte swap on descriptors or frames.
- Established: `if_tgattach` makes one DMA map (`pciio_dmamap_alloc`, size 4, flags = channel word | 0x61). The channel
  word is 0x02000000 for every part, plus 0x1000 (byte stream) for the 5704 ids on a conventional bus. The code does
  compute 0x01000000 for one 5704 function, but then clears that bit and sets 0x02000000 before storing it (0x9384 to
  0x93a0). Buffers are mapped with `kvtophys` and `pciio_dmamap_addr`.
- Established: ring, status and statistics addresses come from `pciio_dmatrans_addr` with the channel word | 0x50.
  Inferred: on a Bridge the command and data mappings differ in their attribute nibbles (0xa3.. and 0xaa..,
  [pciio driver interface](pciio-driver-interface.md)), so both forms in one trace are normal.

## Errors and failure paths

Established. Reset, buffer manager, coalescing or PHY failure prints its message and leaves the interface down. A return
descriptor with flag 0x400 is counted and dropped, as is one without the end flag, shorter than 64 bytes, or longer
than the MTU + 18. A transmit over the MTU is dropped. The interrupt handler has no error branch; the one hardware
error register read found is 0x3c48 in the watchdog.

## Timing and ordering

| Wait | Limit |
|---|---|
| reset: after setting 0x6804 bit 0, then before checking it | 100 us, 400 us (one check) |
| boot-code mailbox | 750 passes of 1 ms |
| buffer manager bit 1 | 10 passes of 1 ms |
| coalescing mode reads 0 | 20 passes of 1 ms |
| MII busy | 50 passes of 1 ms |
| autonegotiation complete | 500 ms in 10 us steps |
| link settled | 500 us in 5 us steps |

The mailbox magic is written after the reset, not before it. Mailbox 0x204 is read back after the unmask.
Shutdown (`tg_shutdown_card`) clears bit 1 of each block's mode register in turn and polls it to 0 in 1 us steps, up
to 2000 passes (4000 for two of them), so a disabled block has to read its enable bit clear.

## 5701 against 5704

Established: the two 5704 ids differ from 0x1645 in the DMA control word, the mbuf pool length, the swap bits and
byte-stream flag on a conventional bus, interrupt line B on function 1, and in reading the NVRAM strap at 0x7014 at
attach, which the 5701 never does. The chip-level differences are on
[the BCM5704 page](https://github.com/jamesbraid/chips/blob/main/devices/bcm5704/README.md#revision-differences).

## Errata

Established: none of the public drivers' BCM5701 B5 workarounds (32-bit DMA reads, receive alignment in PCI-X, write
read-back) is in this object. They are listed on
[the BCM5701 page](https://github.com/jamesbraid/chips/blob/main/devices/bcm5701/README.md#quirks-of-the-b5-in-pci-x).

## Multicast filter

Established: `tg_hash_mcast` (0xc820) runs reflected CRC-32 (polynomial 0xedb88320, initial all ones, no final
complement) over the six address bytes and keeps the low seven bits. Bits 6:5 pick one of four words written from 0x470
and bits 4:0 the bit. All-multicast sets all four words; promiscuous is bit 8 of 0x468.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Initialisation order](#initialisation-order) for what this driver touches; the chip's map is [the BCM5701 registers](https://github.com/jamesbraid/chips/blob/main/devices/bcm5701/registers.md) |
| reset values | [Reset and the boot-code handshake](#reset-and-the-boot-code-handshake); the chip's are on [the BCM5701 page](https://github.com/jamesbraid/chips/blob/main/devices/bcm5701/README.md#reset-values) |
| bring-up sequence | [Initialisation order](#initialisation-order) |
| interrupts | [Interrupts](#interrupts) |
| DMA and descriptor formats | [Descriptors and the status block](#descriptors-and-the-status-block) |
| byte order | [Byte order and DMA mappings](#byte-order-and-dma-mappings) |
| error behaviour | [Errors and failure paths](#errors-and-failure-paths) |
| timing and ordering | [Timing and ordering](#timing-and-ordering) |
| revision differences | [5701 against 5704](#5701-against-5704) |
| software expectations | [PHY and link state](#phy-and-link-state) and the sections above |
| pixel formats and arithmetic | Not applicable: a network controller carries no pixel data |
| algorithms | [Multicast filter](#multicast-filter) |
| errata and driver workarounds | [Errata](#errata) |
| board wiring | [Where the card sits](#where-the-card-sits) |

Checklist: complete

## Not known

| What | What would settle it |
|---|---|
| What 0x5034 reads between reset and the boot code's first write | polling the register from reset on a real part |
| Whether an Origin slot gives the card a 64-bit or 32-bit data phase | the board's REQ64 wiring, or PCISTATE bit 4 read on a machine |
| Which subsystem id row an Origin card carries | a configuration dump of offsets 0x2c to 0x2f |
| Which faults make a real chip set 0x3c48 | fault injection on a real part |

## Cold read

Last read at d23cf8edc0ae on 2026-12-28: 6 gaps fixed, 4 hardware-only, 9 model approximations listed below.

Read against QEMU `sgi-origami` d9d70dba130c (`hw/net/bcm570x.c`, the bcm570x manual page), by reading only; no
guest was run.

- Vital product data: the model has no VPD and its BAR accepts no halfword write or read at 0x50, both of which
  `tg_read_vpd` makes. What an IP27 guest sees from the refused access has not been tried.
- Placement: no IP27 machine in QEMU carries the part, so it has not been exercised behind a Bridge.
- Identity: PCI revision 0 and subsystem 0x8010 are model choices; an Origin card's values are unknown.
- Handshake: 0x5034 always reads 0xffffffff and the mailbox completes at once; real boot-code timing is unknown.
- Buffer manager: the enable bit sets 8 ms after the write; the real start-up time is unknown.
- Link: MAC status bits 3 and 4 never set, so IRIX sees no link change.
- Errors: flow attention 0x3c48 reads back only what was written, so the watchdog's error path never runs.
- DMA control: config 0x6c is stored and has no effect.
- Status block: the model builds it with the receive producer at byte 16 and send consumer at 18 before the swap
  controls; that it lands as IRIX reads it (+0x10 send consumer, +0x12 receive producer) behind a Bridge is unchecked.

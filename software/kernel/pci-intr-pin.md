# PCI interrupt pins on the IP35 bridges

Which Bridge, XBridge or PIC interrupt bit a PCI card's INTA to INTD reaches, as the IRIX 6.5.30 IP35 kernel
computes it, and what is known about how boards wire the pins. Also asked for as: PCI interrupt pin or line, interrupt
input, interrupt bit, pin swizzle, `pcibr_intr_bits`, `pcibr_intr_alloc`, `pciio_intr_alloc`, `int_device`, board
wiring, and the slot-to-interrupt rule on the Origin 350, Origin 300, Fuel and Tezro. The registers are on the
[Bridge](https://github.com/jamesbraid/chips/blob/main/devices/bridge/README.md) and
[PIC](https://github.com/jamesbraid/chips/blob/main/devices/pic/README.md) device pages.

In short: with `s` the slot number counted from 0, INTA and INTC use bit `s`, and INTB and INTD use bit `s ^ 4`. On a
PIC head `s` is the PCI device number minus one. Routine addresses are in `6.5.30/unix.IP35` unless another binary is
named.

## From a driver's request to a bridge bit

- **Line masks (established).** A driver asks for a set of lines: bit 0 is INTA, bit 1 INTB, bit 2 INTC and bit 3
  INTD (the public IRIX 6.5.7 `pciio.h`; the debug line of `pcibr_intr_alloc` names them the same way). The kernel does
  not read the interrupt pin register (configuration offset 0x3d) to pick them; the driver chooses. Most callers pass INTA.
  `if_tgattach` (call at 0xc00000000016b290) and the QLogic fibre channel attach (static routine at
  0xc000000000453f08, call at 0xc000000000454278) pass INTB for function 1 and INTA otherwise. `usb_attach` reads
  offset 0x3d and passes `1 << (pin - 1)` (0xc000000000202d00). `ioc3_attach` passes INTB for the SuperIO side of
  some IOC3s ([IOC3 routines](ip35-ioc3.md#ioc3-driver-routines-of-the-ip35-kernel)). Other callers were not all read.
- `pciio_intr_alloc` (`6.5.30/unix.IP35`, address 0xc0000000000c0a50, 104 bytes): the entry every driver calls. When the words at +8 and +12 of the
  device's info record differ, it replaces the line mask with `pciio_ppb_intr_map(info, lines)` and then calls
  `pcibr_intr_alloc`. The words differ for a function behind a PCI-to-PCI bridge: the bridge driver copies the parent's
  +12 into each child (0xc0000000000bee84), while `pciio_device_info_register` sets both to the device's own vertex.
  Established.
- `pciio_ppb_intr_map` (`6.5.30/unix.IP35`, address 0xc0000000000c00a4, 224 bytes): the standard PCI bridge swizzle. For each bridge above the
  function it rotates each requested line by the device number modulo 4 at that level: line `i` (INTA is 0) becomes
  `(i + d) % 4`, from the 16-word table at 0xc000000001559e20. Established.
- `pcibr_info_get` (`6.5.30/unix.IP35`, address 0xc00000000009e074, 28 bytes): returns the host's record for a function behind a bridge
  (`pciio_hostinfo_get` follows +12), so the slot used below is that of the card holding the bridge. Established.
- `pcibr_intr_bits` (`6.5.30/unix.IP35`, address 0xc0000000000a4bf4, 76 bytes, no frame): the default mapper. It takes the record in `a0`, the line mask in
  `a1` and the slot count in `a2`; the slot `s` is the byte at record +540. If `s` is not below the count the result is
  0. Otherwise INTA or INTC sets bit `s` and INTB or INTD sets bit `s ^ 4` (`xori` at 0xc0000000000a4c0c). A request
  for both groups gets both bits. The public 6.5.7 source has the same rule with the count fixed at 8. Established.
- `pcibr_intr_alloc` (`6.5.30/unix.IP35`, address 0xc0000000000a4f8c, 1552 bytes): calls the mapper through soft +1288 with the highest slot (soft
  +57) plus one as the count. The first caller to claim a bit allocates its crosstalk interrupt and writes the slot
  byte into the bit's three-bit field of the interrupt device register (`pcireg_intr_device_bit_clr` and
  `_bit_set`, 0xc0000000000a5344 and 0xc0000000000a5358). Later users of the same bit are added to the bit's handler
  list and leave the field alone, so a shared bit names one slot. Established.

## Slot numbers and the slot limit

- **Slot and device number (established).** The byte at record +540 counts slots from 0 on every bridge type.
  `pcibr_device_info_new` stores it unchanged (`sb` at 0xc00000000009e108), but on a PIC gives the generic PCI layer
  the slot plus one (0xc00000000009e1ac), and the configuration address adds one too (`pcireg_type0_cfg_addr`, see
  [ip35-pcibr-registers.md](ip35-pcibr-registers.md)). So on a PIC head, PCI device `d` is slot `d - 1`: INTA and INTC
  use bit `d - 1`, INTB and INTD bit `(d - 1) ^ 4`. On a Bridge or XBridge the device number is the slot.
- `pic_attach2` (`6.5.30/unix.IP35`, address 0xc00000000009b884, 3276 bytes): the PIC attach routine. It stores the
  default mapper at soft +1288 (`sd` at 0xc00000000009bac4), sets the highest slot at soft +57 to 3 and the lowest at
  soft +56 to 0 (`sb` at 0xc00000000009ba98 and 0xc00000000009ba9c), and stores no other value in either. Its
  brick-type table writes other bytes (+49 to +51). A PIC head therefore uses bits 0 to 3 for INTA and INTC and bits
  4 to 7 for INTB and INTD, and the two groups never share. Established.
- `xbridge_attach` (`6.5.30/unix.IP35`, address 0xc00000000009c8ac, 3484 bytes): the Bridge and XBridge attach
  routine. It stores the default mapper at soft +1288 (`sd` at 0xc00000000009caec), sets the highest slot at soft +57
  to 7 (`sb` at 0xc00000000009cad8) and the lowest to 0. Established.

## Replacing the mapper

Both attach routines store `pcibr_intr_bits` at soft +1288 (0xc00000000009bac4 and 0xc00000000009caec). Each also
calls `pcibr_hints_get` on the bridge's vertex first and, if the record exists and its word at +24 is nonzero, stores
that word at soft +1288 instead (0xc00000000009c26c and 0xc00000000009d338). Established.

- `pcibr_hints_intr_bits` (`6.5.30/unix.IP35`, address 0xc0000000000a49e0, 76 bytes): stores its second argument at
  +24 of the record that `pcibr_hints_get` returns (`sd` at 0xc0000000000a4a04), and logs through `pcibr_debug` when
  there is no record. Established.

In the public 6.5.7 source the only caller is the VME bus adapter driver, whose mapper returns the line mask unchanged
because its VME chip is wired to all eight inputs. Among the IP35 boot objects only `xiovme.o` refers to the setter
besides `pcibr.o`
([chips, Origin 300 option slots](https://github.com/jamesbraid/chips/blob/main/platforms/ip35/origin300-head-e-option-slots.md)).
Established.

A dual-slot hint (`pcibr_hints_dualslot`) does not change the mapper: the guest is its own slot with its own bits.
That is how some boards wire an IOC3's second interrupt ([Origin 200 slot map](origin200-pci-slots.md)).

## The 6.5.22 kernel

`pcibr_intr_bits` (`6.5.22/unix.IP35`, address 0xc0000000000a6de0) has the same 19 instruction words as the 6.5.30
routine apart from branch displacements. `pic_attach2` (0xc00000000009db24) and `xbridge_attach`
(0xc00000000009eaa8) set the highest slot to 3 and 7, store that mapper at soft +0x508 (pool words
0xc000000001594d28 and 0xc000000001594d58) and apply the same hint override (0xc00000000009e4a8 and
0xc00000000009f534). Established.

## Board wiring

The kernel's arithmetic is what software expects of a board. It does not show which physical pin reaches which bit.

- **INTA is confirmed on some boards (established, public boot logs).** An Origin 350 reports interrupts 0, 2 and 3
  for the IO9's parts at logical devices 0, 2 and 3, which OpenBSD counts from 0
  ([chips, IP35 base I/O wiring](https://github.com/jamesbraid/chips/blob/main/questions/ip35-io9-pci-wiring.md)). Other
  option slot, Origin 300 and Fuel readings are in
  [chips, Origin 300 option slots](https://github.com/jamesbraid/chips/blob/main/platforms/ip35/origin300-head-e-option-slots.md)
  and [chips, PIC connector map](https://github.com/jamesbraid/chips/blob/main/platforms/ip35/pic-option-connector-map.md).
- **Other software agrees (established as code).** OpenBSD's `xbridge.c` and the Linux v7.2-rc7 `pci-xtalk-bridge.c`
  default use `s` and `s ^ 4`, and the SN2 system firmware computes `d - 1` and `(d + 3) & 7` for a PIC, the same
  numbers ([chips, PIC pin formula](https://github.com/jamesbraid/chips/blob/main/devices/pic/README.md#which-pic-pin-an-inta-to-intd-lands-on-and-what-sal-call-0x02000057-returns-snprom-1054-and-443-shub-1)).
  One out-of-tree Linux port for the Origin 350 (commit 9f613a321ea0) takes one input per device and ignores the pin, so
  it differs from IRIX for INTB and INTD.
- **INTB, INTC and INTD on the board: unknown.** A board net list, or an interrupt listing from a running machine
  showing the second function of a dual-function card in an option slot interrupting on bit `s ^ 4`, would settle it.

## Published material

Established as readings of the documents.

- The IRIX Device Driver Programmer's Guide, 007-0911-210 (the revision for 6.5.22, printed page 753), lets a driver
  ask for any combination of the four PCI interrupt lines, and its example asks for A and B together for one function.
  It says nothing about which bridge bit or board pin a line reaches.
- The Tezro Visual Workstation Hardware User's Guide (007-4643-002) and the Origin 300 User's Guide (007-4365-002) were
  read in full text, and the Origin 350 User's Guide (007-4566-001) was searched on all 274 pages for "interrupt",
  "INTA", "IRQ", "IDSEL", "wiring", "jumper" and "PCI slot". None gives an INTA to INTD routing or a slot to interrupt
  table.

## Summary

- INTA and INTC use bit `s`, INTB and INTD bit `s ^ 4`; on a PIC `s` is the device number minus one. Established.
- A function behind a PCI bridge swizzles its pin and uses the bridge card's slot. Established.
- Board wiring of INTB to INTD, and of INTA where no boot log shows it: unknown, see [Board wiring](#board-wiring).

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Bridge registers](https://github.com/jamesbraid/chips/blob/main/devices/bridge/README.md#register-inventory) and [PIC](https://github.com/jamesbraid/chips/blob/main/devices/pic/README.md) |
| reset values | [Bridge reset expectations](https://github.com/jamesbraid/chips/blob/main/devices/bridge/README.md#reset-expectations) |
| bring-up sequence | [From request to bit](#from-a-drivers-request-to-a-bridge-bit) and [Replacing the mapper](#replacing-the-mapper) |
| interrupts | [From request to bit](#from-a-drivers-request-to-a-bridge-bit) and [Bridge interrupts](https://github.com/jamesbraid/chips/blob/main/devices/bridge/routing-and-diagnostics.md#interrupts) |
| DMA and descriptor formats | Not applicable: interrupt pins move no data |
| byte order | Not applicable: no multi-byte data crosses the pins |
| error behaviour | A slot at or above the limit gets no bits ([mapper](#from-a-drivers-request-to-a-bridge-bit)) |
| timing and ordering | [Interrupt delivery as crosstalk writes](https://github.com/jamesbraid/chips/blob/main/devices/bridge/family.md#interrupt-delivery-as-crosstalk-writes) |
| revision differences | [6.5.22](#the-6522-kernel); [PIC against Bridge](#slot-numbers-and-the-slot-limit) |
| software expectations | [From request to bit](#from-a-drivers-request-to-a-bridge-bit) and [Board wiring](#board-wiring) |
| pixel formats and arithmetic | Not applicable: no pixel data |
| algorithms | [Slot numbers](#slot-numbers-and-the-slot-limit) and the bridge swizzle above |
| errata and driver workarounds | [Replacing the mapper](#replacing-the-mapper), the VME adapter's mapper |
| board wiring | [Board wiring](#board-wiring) |

Checklist: complete

## Cold read

Last read at 901eb73aee94 on 2026-12-28: 5 gaps fixed, 1 hardware-only, 2 model approximations listed below. Read against
QEMU `sgi-origami` at d9d70dba130c. The hardware-only gap is the board wiring of the pins
([Board wiring](#board-wiring)).

- The model wires INTB and INTD to bit `s ^ 4` on the Bridge, on PIC heads and on option slots. That is what software
  computes, not a traced board.
- The model's IO9 wiring refuses any pin but INTA for the IOC4, ISP12160, BCM5701 and ICE1724.

# Bridge register accessors in the IP35 pcibr object

Register accessor routines of the PCI bridge driver, read from the object `6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o` (an ELF object whose `.text` offsets are given as addresses). Each accessor takes the bridge as its first argument in one of two forms: the soft state, whose halfword at +114 selects one of four register layouts and whose doubleword at +8 is the register window, or the register window itself, recognised by the bits 63, 60 and 57 all being set, in which case the widget id word at window +4 selects the layout. The layouts are numbered here by the soft-state value: 3 and 2 use 64-bit registers, 0 and 1 use 32-bit ones. The accessors differ in the register they reach; the same layout test, the same range assertions that continue after a failure and the same unknown-layout panic wrap each of them.

Also called: pcibr, the `pcireg_*` accessors, the IRIX Bridge driver. The chips they serve are Bridge (layout 0), XBridge (1), PIC (2) and TIOCP (3); the soft-state halfword at +114 is `bs_bridge_type`, the window at +8 is `bs_base` and the halfword at +116 is `bs_bridge_mode` (member names from the `pcibr_soft_s` debug information of `6.5.30/unix.IP35`). The chips themselves are described on the [Bridge and XBridge](https://github.com/jamesbraid/chips/blob/main/devices/bridge/README.md) and [PIC](https://github.com/jamesbraid/chips/blob/main/devices/pic/README.md) pages of the chips repository.

**Views of the widget id word and the interrupt address registers (established for the instructions).** The registers sit in 8-byte slots on a big-endian machine, so a 32-bit register is the low word of its slot, reached at slot +4. The widget id word is therefore the 32-bit word at window +4 (`pcireg_control_get`, `lw` at displacement 4 of the raw window pointer, address 0xc0000000000acaa8 in `6.5.30/unix.IP35`), which is the low half of the register at window +0; a register list that counts slots shows it as a 4-byte access at 0x0. The interrupt address register of pin n is a 32-bit word at 0x134 + 8n on the two 32-bit layouts (`pcireg_intr_addr_get`, `lw` at displacement 0x134, address 0xc0000000000b2870 of the same kernel) and a doubleword at 0x130 + 8n on the two 64-bit layouts (`ld` at displacement 0x130, addresses 0xc0000000000b28ec and 0xc0000000000b28fc). The same two instruction forms are in `6.5.30/unix.IP27` (`pcireg_control_get` 0xc00000000007f0cc, `pcireg_intr_addr_get` 0xc000000000084e94 and 0xc000000000084f10). Bits 11:1 of the widget id word are the manufacturer number in the public Linux crosstalk widget header (v5.3, `arch/mips/include/asm/xtalk/xwidget.h`), which gives 54 to the first bridge and 36 to the later one; the pairs the kernel accepts match those values (inferred, since the kernel names no field). `defs/pcibr.toml` in the chips repository states the same views.

## Register map

Established: each `pcireg_*` routine of `6.5.30/unix.IP35` (0xc0000000000ac608 to 0xc0000000000b6f70) was run at instruction level over a register window that logs every load and store, once for each of the four layout values, with all-zero and all-one window contents. "Slot" is the offset of the 8-byte slot. Layouts 0 and 1 load and store the 32-bit word at slot + 4; layouts 2 and 3 use the doubleword at the slot. Set, bit-set and bit-clear forms of the control, link configuration and interrupt registers read and write the whole register; where only some bits change, the field is given. "Caller" is the routine holding a direct `jal`; "none" means the linked kernel has no direct call.

| Slot | Register | `pcireg_` routines | Fields and layout differences | Callers in IRIX |
|---|---|---|---|---|
| 0x0 | widget identification | `id_get` | `id_get` returns the word or doubleword | `xbridge_attach`, `pic_attach2`; every raw-pointer dispatch reads +4 |
| 0x8 | bus status | `stat_get`, `mode_get` | `mode_get` returns bit 33 on layouts 2 and 3; it returns 0 without an access on 0 and 1 | attach, `pcibr_slot_attach`, `save_bridge_err` |
| 0x10, 0x18 | widget error address | `bus_err_get` | 0 and 1: upper word at 0x10, lower at 0x18, joined; 2 and 3: the doubleword at 0x18 | error interrupt, `pcibr_error_dump` |
| 0x20 | widget control | `control_get`, `_set`, `_bit_set`, `_bit_clr`, `speed_get`, `ssram_size_set` | `speed_get`: bits 5:4, and 0 without an access on layout 0. `ssram_size_set`: bits 18:17 on layout 0; 1 to 3 panic first | attach, `pcibr_map`, `pcibr_unmap`, `pcibr_init_ext_ate_ram` |
| 0x28 | widget request time-out | `req_timeout_get`, `_set` | whole register | set: `pic_attach2` |
| 0x30, 0x38 | interrupt destination | `intr_dst_get`, `_set`, `_addr_get`, `_addr_set`, `_target_id_get`, `_target_id_set` | 0 and 1: word 0x30 holds target widget in 19:16 and address 47:32 in 15:0, word 0x38 address 31:0. 2 and 3: one doubleword at 0x38 with target in 51:48 and address 47:0 | `pcibr_setwidint`; the getters at attach |
| 0x40 | error command word | `cmdword_err_get` | whole register | error interrupt, `pcibr_error_dump` |
| 0x48 | link configuration | `llp_cfg_get`, `_set` | layout 3 panics; `_set` reads the register back | none |
| 0x50 | target flush | `tflush_get` | the result is asserted to be 0 | after DMA-map, device-register and interrupt changes |
| 0x58 | auxiliary error command word | `linkside_err_get` | whole register | `pcibr_error_dump` |
| 0x60, 0x68 | response-buffer error | `resp_err_get`, `_addr_get`, `_buf_get`, `_dev_get` | 0 and 1: upper word at 0x60, lower at 0x68. 2 and 3: `_get` and `_addr_get` load 0x68, `_buf_get` and `_dev_get` load 0x60. Buffer is bits 19:16, device 22:20, address 47:0 | `pcibr_dmard_error`, `pcibr_error_dump` |
| 0x78 | link-side error address | `linkside_err_addr_get` | layouts 0 and 1 panic | `pcibr_error_dump` |
| 0x80 | direct map | `dirmap_get`, `_set`, `_wid_set`, `_diroff_set`, `_add512_set`, `_add512_clr` | widget 23:20, offset 16:0, 512 MB bit 17 | `pcibr_directmap_init` |
| 0x90 | SSRAM parity error or map fault address | `ssram_parity_get`, `map_fault_get` | both load the word at 0x94 on layouts 0 and 1. `ssram_parity_get` panics on 2 and 3, `map_fault_get` on 0 | `pcibr_error_dump` |
| 0xa0 | arbitration | `arbitration_get`, `_set`, `_bit_set`, `_bit_clr` | whole register | `_bit_set` 0xf00000 from the error interrupt; `_get` from the dump |
| 0xb0 | one-wire bus, or parity error | `nic_addr`, `parity_err_get` | `nic_addr` returns the address window + 0xb4 and makes no access. `parity_err_get` loads 0xb0 on 2 and 3 and panics on 0 and 1 | `nic_addr` at attach; `parity_err_get` from the dump |
| 0xc0 | PCI bus time-out | `timeout_get`, `_set`, `_bit_set`, `_bit_clr` | whole register | attach |
| 0xc8 | type 1 configuration control | `type1_cntr_get`, `_set` | whole register | `_set`: `pcibr_func_config_addr`, with bus in 23:16 and slot in 15:11 |
| 0xd0, 0xd8 | PCI bus error address | `pci_bus_addr_get`, `pci_bus_addr_addr_get` | 0 and 1: two words joined, upper first. 2 and 3: the doubleword at 0xd8. `_addr_get` keeps 47:0 | error dump and PIO-error check |
| 0x100 | interrupt status | `intr_status_get` | whole register | error interrupt and PIO-error paths |
| 0x108 | interrupt enable | `intr_enable_get`, `_set`, `_bit_set`, `_bit_clr` | whole register | attach, connect, disconnect, master time-out work |
| 0x110 | interrupt reset | `intr_reset_set`, `_bit_set` | `_bit_set` reads, ORs and writes | attach, error clean-up, error interrupt, slot probe |
| 0x118 | interrupt mode | `intr_mode_get`, `_set`, `_bit_set`, `_bit_clr` | whole register | `_set` at attach |
| 0x120 | interrupt device | `intr_device_get`, `_set`, `_bit_set`, `_bit_clr` | whole register | attach, `pcibr_intr_alloc`, `pcibr_intr_free` |
| 0x128 | host error field | `intr_host_err_get`, `_set` | whole register | `_set`: `pcibr_setwidint` |
| 0x130 + 8n | interrupt address, n 0 to 7 | `intr_addr_get`, `_set`, `_addr`, `_vect_get`, `_vect_set`, `_addr_get`, `_addr_set` | 0 and 1: vector 7:0, address 47:38 in 17:8. 2 and 3: vector 55:48, address 47:0 | `pcibr_intr_connect`, `pcibr_setpciint`, `pic_pio_flush_new` |
| 0x170, 0x178 | interrupt view and multiple | `intr_view_get`, `intr_multiple_get` | layout 0 returns 0 without an access | `intr_multiple_get` from the dump |
| 0x180 + 8n, 0x1c0 + 8n | force always and force with pin, n 0 to 7 | `force_always_set`, `_addr_get`, `force_intr_set` | layout 0 panics; the sets store 1 | `pic_pio_flush_new`, `pcibr_force_interrupt` |
| 0x200 + 8n | device n | `device_get`, `_set`, `_bit_set`, `_bit_clr` | n 0 to 7 on layouts 0 and 1, 0 to 3 on 2 and 3 | slot set-up, flag and endian routines |
| 0x240 + 8n | write-buffer flush, device n | `wrb_flush_get` | same index limits; the result is asserted to be 0 | `ate_write`, `pcibr_intr_func`, write-gather flush |
| 0x280, 0x288 | response-buffer allocation, even and odd | `rrb_get`, `_set`, `_bit_set`, `_bit_clr` | `_get` and `_set` check the index is 0 or 1; the bit forms do not | `do_pcibr_rrb_*`, `pic_attach2` |
| 0x290, 0x298 | response status and clear | `rrb_status_get`, `rrb_clear_set` | whole register | `do_pcibr_rrb_clear` |
| 0x600, 0x608, 0x610 | PCI-X bus error address, attribute, data | `pcix_bus_err_addr_get`, `_attr_get`, `_data_get` | layouts 0 and 1 panic | `pcibr_error_dump` |
| 0x618, 0x620 | PCI-X PIO split address, attribute | `pcix_pio_split_addr_get`, `_attr_get` | layouts 0 and 1 panic | `pcibr_error_dump` |
| 0x628, 0x630 | PCI-X request error attribute, address | `pcix_req_err_attr_get`, `_addr_get` | layouts 0 and 1 panic | `pcibr_error_dump` |
| 0x10000 + 8n | internal translation entry | `int_ate_get`, `_set`, `_addr` | doubleword on every layout; n 0 to 128 on layout 0, 0 to 1024 otherwise | `_set`: attach, `ate_write`. `_get`: none |
| 0x20000 + 0x1000 d + 0x100 f + r | type 0 configuration | `type0_cfg_addr` | address only; d is the slot, plus 1 on layouts 2 and 3 | `pcibr_func_config_addr` |
| 0x28000 + 0x100 f + r | type 1 configuration | `type1_cfg_addr` | address only; f is the function, r the register rounded to 4 | `pcibr_func_config_addr` |
| 0x80000 + 8n | external translation RAM | `ext_ate_get`, `_set`, `_addr` | no bounds check; layouts 1 to 3 panic first and then access | `pcibr_init_ext_ate_ram`, `ate_write` |

A panic call ends the routine on a running system; where the table says an access follows, that is only what the instructions after the call do.

## Accessor readings

- `pcireg_wrb_flush_get` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 596 bytes at address 0x171b0): reads one device's write-response flush register from a PCI bridge and returns what it holds.
- `pcireg_type0_cfg_addr` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 688 bytes at address 0x1879c): computes the address through which a device's type 0 PCI configuration register is reached.
- `pcireg_int_ate_get` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 620 bytes at address 0x19184): reads one internal address-translation entry of the bridge.
- `pcireg_int_ate_set` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 620 bytes at address 0x193f0): writes one internal address-translation entry of the bridge.
- `pcireg_int_ate_addr` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 596 bytes at address 0x1965c): returns the address of one internal address-translation entry instead of reading it.
- `pcireg_device_bit_set` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 564 bytes at address 0x16d40): sets bits in one device's control register of the bridge.
- `pcireg_device_bit_clr` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 572 bytes at address 0x16f74): clears bits in one device's control register of the bridge.
- `pcireg_intr_addr_vect_set` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 572 bytes at address 0x1592c): sets the interrupt vector field of one PCI interrupt's destination register.
- `pcireg_intr_addr_addr_set` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 588 bytes at address 0x15d98): writes the target address part of one PCI interrupt's destination register.
- `pcireg_intr_addr_addr_get` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 560 bytes at address 0x15b68): reads back the target address of one PCI interrupt's destination register.

## Driver routines

Object addresses are `.text` offsets in `6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`. Flag names are those of the public `pciio.h` and `pcibr.h` headers; the address-translation and 64-bit attribute names are those of `bridge.h`.

- `pcibr_dmamap_pciaddr_get` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 8 bytes at address 0x3a9c): returns the doubleword at +56 of a DMA-map record, the PCI address of the mapping (`bd_pci_addr`, name from the public source). No frame and no conditional path. Established.
- `pcibr_flags_to_ate` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 180 bytes at address 0x4c88): turns mapping flags into the low bits of a translation entry. The bits are valid 0x1, coherent 0x2, precise 0x4, prefetch 0x8 and barrier 0x10. It starts from valid and coherent, then applies, in this order so that a later flag wins: `DMA_DATA` (0x20) prefetch on and barrier off; `DMA_CMD` (0x10) barrier on and prefetch off; `PREFETCH` (0x400) and `NOPREFETCH` (0x800); `BARRIER` (0x400000) and `NOBARRIER` (0x800000); the bridge's own `PREFETCH` (0x40000) and `NOPREFETCH` (0x80000); `PRECISE` (0x100000) and `NOPRECISE` (0x200000). It reads no memory. Established.
- `pcibr_flags_to_d64` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 428 bytes at address 0x2228): turns mapping flags (`a0`) into the attribute bits of a 64-bit direct address for the bridge in `a1`. Prefetch is bit 59, precise 58, virtual channel 57, barrier 56 and byte swap 55. It asserts that `VCHAN1` (0x2000000) comes with `DMA_A64` (0x40), then applies the data, command, prefetch, barrier and precise flags in the same order as `pcibr_flags_to_ate`, starting from zero. Layouts 1 and 2 alone also honour `BYTE_STREAM` (0x1000, sets bit 55) and `WORD_VALUES` (0x2000, clears it), after the generic flags and before the barrier pair. `VCHAN1` sets bit 57 and `VCHAN0` (0x1000000) clears it. When bit 0 of the halfword at +116 is set, the bridge is in PCI-X mode and only bits 55 and 56 survive. Established.
- `pcibr_thread_setup` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 120 bytes at address 0x7854): creates the interrupt thread of a PCI interrupt. It records the thread priority, a halfword taken from its third argument, at offset +72 of the record passed first, and atomically ORs 0x300 into the word at offset +40. It uses a 64-byte frame, retries the atomic update until it succeeds, builds the thread name pcibr_intrd[0x%x] from the second argument and returns the result of the call that starts the thread. Established.
- `pcibr_disable_mst_timeout_work` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 84 bytes at address 0xeb48): takes the bridge in `a0` and calls `pcireg_intr_enable_get`, `pcireg_intr_enable_bit_clr` with 0x400000800, and `pcireg_intr_enable_get` again, so it clears interrupt enable bit 11 (PCI master time-out) and bit 34. It returns 1 if the two readings differ and 0 if they are equal. Established.
- `pcibr_enable_mst_timeout_work` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 84 bytes at address 0xeb9c): takes the bridge in `a0` and calls `pcireg_intr_enable_get`, `pcireg_intr_enable_bit_set` with 0x400000800, and `pcireg_intr_enable_get` again, so it sets interrupt enable bit 11 (PCI master time-out) and bit 34. It returns 1 if the two readings differ and 0 if they are equal. Established.
- `pcibr_device_write_gather_flush` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 28 bytes at address 0x554): calls `pcireg_wrb_flush_get` with its two arguments, the bridge and the device, and discards the result. `pcibr_write_gather_flush` (0x1214) takes a PCI connection vertex, finds the bridge and slot and calls it. Established.

## Error interrupt

- `pcibr_error_intr_handler` (`6.5.30/usr/cpu/sysgen/IP35boot/pcibr.o`, occupies 1460 bytes at address 0x9bb4): handler for a PCI bridge's own error interrupt. It takes the bridge soft state in `a0`, logs and counts the error bits of interrupt status, disables noisy ones on one chip, panics on fatal ones and writes interrupt reset. The linked copy at 0xc0000000000a7274 of `6.5.30/unix.IP35` differs only in operands the linker fills in. Established, read in full.

  1. It panics unless the argument is on `pcibr_list`. If `hubii_check_widget_disabled` (node from bits 39:33 of `bs_base`, widget `bs_xid`) says the link is down, it re-arms itself with a one-tick `timeout`, counts it in `bs_errinfo.bserr_toutcnt` and returns.
  2. It reads interrupt status and returns if no bit from 8 up is set. If any of bits 11, 15, 34 or 38 is set (0x4400008800, the PIO master errors) it calls `pcibr_pioerr_check` (0x9a4c), which compares the PCI bus error address with every PIO map of every slot and adds one to each match.
  3. For each set status bit from 8 to 63, except 31, it counts in `bs_errintr_stat[n]` (count, tick of the last report, count at the last report). Where the interval is over 100 ticks and the whole-number rate per tick over 100 it prints "Error rate". With `bs_busnum` 0, bit 18 (LLP transmitter retry) is treated apart: a nonzero rate with at least 100 errors in the interval prints "Excessive error interrupts" when the rate exceeds the last one printed, and 10000 errors within the same tick update the recorded tick and count.
  4. Only on layout 2 (PIC) revision 1 (low four bits of `bs_rev_num`), and only while status bit 40 is clear, a bit counted more than 10000 times is added to a mask that is cleared from interrupt enable under `bs_lock`.
  5. It drops bit 24 (invalid address) when the widget error address ANDed with 0xffc00000 is 0xc00000 and the command word ANDed with 0xf07f00 is 0x402000.
  6. `bridge_errors_to_dump` gains bits 0x4400008800 when `pcibr_pioerr_dump` is set and loses them when not; a surviving status bit prints "BRIDGE ERR_STATUS" and calls `pcibr_error_dump`.
  7. It dumps and panics on PIC revisions 1 and 2 with status bit 20 or 21, and on any layout with a bit of 0x22133fc06000 (13, 14, 22 to 29, 32, 33, 36, 41, 45).
  8. It writes interrupt reset: on layouts 0 and 1 the group mask below, on 2 and 3 the status with bit 6 added. On PIC revision 1 with status bit 40 it then ORs 0xf00000 into the arbitration register. Last, it atomically sets `bs_errinfo.bserr_intstat` to 0.

`pcibr_errintr_group` (object address 0x99c8) builds the group mask from status; established.

| Status bits set | Reset bit written |
|---|---|
| any | 6 |
| 10 to 15 | 0 |
| 16, 30 | 1 |
| 17 to 21 | 2 |
| 23, 24, 25, 27 | 3 |
| 9, 26, 28 | 4 |
| 22, 29 | 5 |

## What the driver expects of the chip

Established as software expectations; none of it shows what silicon does.

- Target flush and write-buffer flush loads return 0; anything else trips an assertion.
- Control and link configuration are read back after each write.
- A translation entry is written as one doubleword. Nothing in the linked IP35 kernel calls `int_ate_get`.
- Writing a group bit to interrupt reset clears the status bits of that group, on the 32-bit layouts.
- On the 64-bit layouts, writing back the status value clears it.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Register map](#register-map) |
| reset values | Not applicable: no accessor writes or assumes a power-up value; the chips' values are on the [Bridge](https://github.com/jamesbraid/chips/blob/main/devices/bridge/README.md) and [PIC](https://github.com/jamesbraid/chips/blob/main/devices/pic/README.md) pages. |
| bring-up sequence | Not applicable: attach is outside these accessors; see the [software expectation sequences](https://github.com/jamesbraid/chips/blob/main/devices/bridge/README.md#software-expectation-sequences). |
| interrupts | [Error interrupt](#error-interrupt) and the interrupt rows of the [register map](#register-map) |
| DMA and descriptor formats | [Driver routines](#driver-routines) (translation entry and 64-bit attribute bits) and [accessor readings](#accessor-readings) |
| byte order | The swap attribute in [driver routines](#driver-routines); the chip-side controls are on the [byte order page](https://github.com/jamesbraid/chips/blob/main/devices/bridge/byte-order.md). |
| error behaviour | [Error interrupt](#error-interrupt) |
| timing and ordering | [What the driver expects of the chip](#what-the-driver-expects-of-the-chip) |
| revision differences | The layout columns of the [register map](#register-map) and the PIC revision tests under [error interrupt](#error-interrupt) |
| software expectations | [What the driver expects of the chip](#what-the-driver-expects-of-the-chip) |
| pixel formats and arithmetic | Not applicable: a PCI bridge carries no pixel formats. |
| algorithms | Error-rate counting under [error interrupt](#error-interrupt) |
| errata and driver workarounds | The PIC revision 1 and 2 tests under [error interrupt](#error-interrupt); Bridge revision gates are on the [Bridge page](https://github.com/jamesbraid/chips/blob/main/devices/bridge/README.md). |
| board wiring | Not applicable: the accessors are the same on every board. |

Checklist: complete

## Cold read

Last read at 4f6009982322 on 2026-12-28: 9 gaps fixed, 2 hardware-only, 4 model approximations listed below.

Hardware-only: what a 64-bit load of an internal translation entry returns (a read of a written entry on a real Bridge
would settle it); what bits 23:20 of the PIC arbitration register change after an arbitration error (a PIC
specification would settle it).

Model approximations (QEMU `sgi-origami` at d9d70dba130c, read, not run):

- The Bridge and XBridge models refuse a 64-bit load of a translation entry, which `int_ate_get` issues; the linked
  IP35 kernel has no caller.
- The XBridge model logs the write of response clear (0x298), which `do_pcibr_rrb_clear` makes, as unimplemented.
- The PIC model has no error address (0x10, 0x18), error command word, response or link-side error, arbitration,
  time-out, interrupt multiple, write-buffer flush or PCI-X error registers. Loads return 0 and stores are logged, so
  the flushes succeed but the error dump reads nothing.
- The Bridge model's interrupt reset acts on group bits 0, 3, 4 and 6 only; it raises no error in the other groups.

# IP35 kernel: how a PCI interrupt is re-posted after its handlers finish

How the IRIX 6.5.30 IP35 kernel dispatches a PCI interrupt and re-posts one whose pin is still high, with the Bridge,
XBridge and PIC registers it uses. A Bridge-family chip sends one interrupt packet when a pin rises, so if the
processor clears the node's pending bit while the pin stays high, only the kernel's re-post raises it again. The page
ends with what the chip must do for that to work.

Also asked for as: interrupt re-arm, level-triggered or held INTx, INTA to INTD stuck pin, `pcibr_force_interrupt`,
`pcibr_intr_func`, `pcibr_intrd`, `pcibr_intr_connect`, `pcireg_force_intr_set`, force interrupt, force-with-pin,
`b_force_pin`, `b_int_status`, `b_int_enable`.

Everything is from `6.5.30/unix.IP35` (13,104,040 bytes, with symbols and DWARF), read with the MIPS disassembler;
structure and member names are from its DWARF. The miniroot kernel of the installation boot set is another link of the
same release and holds the same code at addresses 0x7b30 lower (0x7b34 lower for `pic_attach2` and `xbridge_attach`).
The IP27 kernel has the same routines ([IP27 interrupt dispatch](ip27-interrupt-dispatch-and-preemption.md)).
Labels follow [AGENTS.md](../../AGENTS.md): established, inferred, unknown.

## Bridge kinds

The halfword `bs_bridge_type` (+114 of `pcibr_soft_s`) picks the register widths and the re-post method. **Established.**

| Kind | Chip | Set by | Re-post |
|---:|---|---|---|
| 0 | Bridge | `xbridge_attach` (0xc00000000009cb14) | software sets the node's pending bit |
| 1 | XBridge (part 0xd002, manufacturer 36) | `xbridge_attach` (0xc00000000009d3e4) | chip force register, 32-bit |
| 2 | PIC (parts 0xd102, 0xd112) | `pic_attach2` (0xc00000000009ba84) | chip force register, 64-bit |
| 3 | TIOCP (parts 0xe000, 0xe010) | not read | chip force register, 64-bit |

Kinds 2 and 3 use 64-bit accesses. Kinds 0 and 1 use 32-bit accesses to the low half of the same big-endian 64-bit
slot, at the offset plus 4. The part and kind 3 names are from the
[chips PIC page](https://github.com/jamesbraid/chips/blob/main/devices/pic/README.md).

## Registers

Offsets are from the bridge's register base. **Established** for every access.

| Offset | Register | Kernel use |
|---|---|---|
| `+0x50` | widget target flush | read after every enable change; the value must be 0 or `pcireg_tflush_get` (0xc0000000000ae584) asserts |
| `+0x100` | interrupt status, bit n = pin n | read by the kind 0 re-post only |
| `+0x108` | interrupt enable, bit n = pin n | read-modify-write to set and clear (0xc0000000000b1554, 0xc0000000000b13d4) |
| `+0x130 + 8n` | pin n destination address and vector | written by `pcibr_setpciint` (0xc0000000000a57d8) when the pin is first connected; field layout is on the chips [PIC](https://github.com/jamesbraid/chips/blob/main/devices/pic/README.md) and [Bridge](https://github.com/jamesbraid/chips/blob/main/devices/bridge/README.md) pages |
| `+0x1c0 + 8n` | force interrupt for pin n | write 1 (0xc0000000000b3da4); never read |
| `+0x240 + 8n` | write request buffer flush for slot n | read before a handler on a shared pin; must be 0 or `pcireg_wrb_flush_get` (0xc0000000000b4870) asserts. Kinds 0 and 1 take n 0 to 7, kinds 2 and 3 take 0 to 3 |

`pcireg_force_intr_set` panics for kind 0 and for kind -1, so neither writes a force register. **Established.**

## Connecting a pin

- `pcibr_intr_alloc` (0xc0000000000a4f8c) maps the device's lines to bridge pins with the routine held at
  `bs_intr_bits`, by default `pcibr_intr_bits` (0xc0000000000a4bf4): for slot s, INTA and INTC give pin s, INTB and
  INTD give pin s ^ 4. It takes a node interrupt level with `xtalk_intr_alloc_nothd`, so the level itself has no
  thread. **Established.**
- Each handler is a `pcibr_intr_s`: `pi_flags` at +0 (bit 0 connected, bit 1 no thread), function at +24, argument
  at +32. Bit 1 is set only when the device descriptor carries `D_INTR_NOTHREAD` (0x4), so handlers run in their own
  threads by default. **Established.**
- `pcibr_intr_connect` (0xc0000000000a5880) sets bit 0; on a pin's first connect it connects the node level to
  `pcibr_intr_func` with the pin's record; then it sets the pins' enable bits and reads the target flush register,
  under the bridge lock (`bs_lock`, +140). **Established.**

The record for a pin is `pcibr_intr_wrap_s`: `iw_soft` +0, `iw_ibit` (pin number) +8, `iw_list` (handlers) +16,
`iw_hdlrcnt` (threaded handlers in flight) +24, `iw_shared` +28.

## Dispatch

The node's level handler reads the pending word and writes the level number, bit 8 clear, to the pending-modify
register (0xc0000000000602f0, in a routine with no symbol of its own) before it calls anything. It then calls
`pcibr_intr_func` (0xc0000000000a5cfc, 592 bytes), which does this. **Established.**

1. On a PIC of revision 1, clear and set the pin's enable bit under the bridge lock.
2. Return if `iw_hdlrcnt` is not zero.
3. First pass over the list: for each connected threaded handler, add one to `iw_hdlrcnt` (load-linked and
   store-conditional), queue the pin record for it with `pcibr_wrap_put` and post its semaphore (`vsema`,
   0xc0000000000a5e54).
4. If the list has connected handlers with no thread, make a second pass and call them. Then, if `iw_hdlrcnt` is
   zero, call `pcibr_force_interrupt` (0xc0000000000a5f3c).
5. If the list has no connected handler at all, clear the pin's enable bit and read the target flush register
   (0xc0000000000a5e78 to 0xc0000000000a5eac). Handler return values play no part.

In both passes, when `iw_shared` is nonzero the slot's write request buffer flush register is read before the handler
is called or woken.

Each thread runs the body at 0xc0000000000a4e20: call the handler, take the pin record from the queue
(`pcibr_wrap_get`), subtract one from `iw_hdlrcnt`, call `pcibr_force_interrupt` if it reached zero
(0xc0000000000a4e88), then wait on the semaphore again. **Established.**

So the re-post happens when the last threaded handler for the pin finishes, or at the end of a dispatch that called
unthreaded handlers and left none threaded in flight. An interrupt that arrives while threads are running is dropped at
step 2 with its pending bit already cleared; the final re-post is what recovers it. **Established.**

## The re-post

`pcibr_force_interrupt` (0xc0000000000a4d38, 232 bytes) takes the pin record.

- Kind not zero: call `pcireg_force_intr_set` for the pin and return. It does not look at the pin status first.
  **Established.**
- Kind zero: read interrupt status. If the pin's bit is set, take the interrupt's vector and target processor from the
  crosstalk layer and store `vector | 0x100` (bit 8 means set) to the target node's pending-modify register:
  0x9200000001800090 for processor interface 0, 0x9200000001a00090 for interface 1 (bit 1 of the byte at +1320 of the
  processor's per-processor data), plus the node number shifted left 33. The bridge is not written. **Established.**

## What the chip must do

- A write to `+0x1c0 + 8n` must send pin n's packet, as programmed at `+0x130 + 8n`, while the pin is still high.
  Without it an edge-only bridge loses a held interrupt. **Inferred** from the kernel relying on the write and from
  the accessor's name.
- The same write must send nothing while the pin is low. The kernel forces after every dispatch, so a packet for a
  low pin would dispatch and force again without end. **Inferred.** The public SN2 PIC header says the same of this
  register ([chips PIC page](https://github.com/jamesbraid/chips/blob/main/devices/pic/README.md#interrupt-packets-edge-only-delivery-recovery-by-software)).
- Status bit n must follow the pin's level, not latch. A kind 0 re-post reads it, and a latched bit would re-post
  forever. **Inferred.**
- This path forces only a pin it has enabled: the dispatcher runs for enabled pins and does not force a pin it
  masks. It gives no reason for a force to reach a disabled pin. **Inferred.** (The PIC programmed-I/O flush
  workaround is a different path, described on the chips PIC page.)
- The force may arrive at once or later. The level is cleared before dispatch, so either order leaves it pending.
  **Inferred.**
- Kind 1 and 2 bridges need no mechanism that re-sets a cleared pending bit by itself; this kernel re-posts in
  software. **Established** for the kernel.

## PIC revision 1

`bs_rev_num` (+120) holds `((id >> 28) & 0xf) | (((id >> 12) & 0xffff) << 4)`, built by `pic_attach2` from the
identification register (0xc00000000009b908 to 0xc00000000009bab8): revision in the low four bits, part number above.
The dispatcher's test is `(1 << (bs_rev_num & 0xf)) & 2` (0xc0000000000a5ee0), which is true for revision 1 (revision
A) only; revisions 2 and 3 skip the enable toggle. `pic_attach2` makes the same test at 0xc00000000009bde0 before it
writes the control register. **Established** for the code; that the revision is bits 31:28 of the hardware register is
**inferred** from the shifts.

Why revision 1 needs the toggle, and whether setting an enable bit while the pin is high sends a packet, is
**unknown**: a PIC specification stating how the enable bit and the edge detector interact would settle it. The kernel
does not depend on the answer, since the end of the dispatch forces the pin anyway.

The PROM has its own interrupt-line test, which is a different thing
([IP35 PROM reset barrier](https://github.com/jamesbraid/chips/blob/main/software/firmware/ip35/ip35-prom-reset-barrier.md)).

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Registers](#registers) |
| reset values | Not applicable: the path relies on no reset value; chip resets belong to the chip pages. |
| bring-up sequence | [Connecting a pin](#connecting-a-pin) |
| interrupts | [Dispatch](#dispatch) and [the re-post](#the-re-post) |
| DMA and descriptor formats | Not applicable: the path moves no data. |
| byte order | [Bridge kinds](#bridge-kinds): 32-bit accesses go to the low half of the 64-bit slot. |
| error behaviour | [Registers](#registers) for the panic and assertions, [Dispatch](#dispatch) for masking a pin with no handler. |
| timing and ordering | [Dispatch](#dispatch) and [what the chip must do](#what-the-chip-must-do) |
| revision differences | [Bridge kinds](#bridge-kinds) and [PIC revision 1](#pic-revision-1) |
| software expectations | [What the chip must do](#what-the-chip-must-do) |
| pixel formats and arithmetic | Not applicable: no pixel data. |
| algorithms | [Dispatch](#dispatch) |
| errata and driver workarounds | [PIC revision 1](#pic-revision-1) |
| board wiring | [Connecting a pin](#connecting-a-pin) for slot and line to pin; slot wiring belongs to the board pages. |

Checklist: complete

## Cold read

Last read at e5ee70ec5351 on 2026-12-28: 9 gaps fixed, 2 hardware-only, 4 model approximations listed below.

Read against QEMU `sgi-origami` bd78d032e02e (`hw/pci-host/sgi-pic.c`, `sgi-bridge.c`, `sgi-xbridge.c` and the PIC and
Bridge manual pages), by reading only. The hardware-only gaps are what the force registers do in silicon (only the
public header and the kernel's reliance describe it), and whether setting an enable bit on a high pin sends a packet,
which also covers why PIC revision 1 toggles it.

- PIC: a cleared pending bit for a held input is set again 1 ms later. No hardware source; this kernel does not need
  it.
- PIC and XBridge: a force to a disabled pin sends nothing.
- PIC: the write request buffer flush at `+0x240 + 8n` is not modelled; the read returns 0, which passes the kernel's
  assertion, and logs as unimplemented.
- PIC: the model reports revision 3, so the revision 1 enable toggle never runs.

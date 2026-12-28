# ide for IP30: how its Heart tests treat a widget error

`ide` is the standalone diagnostic that installs as `sbin/stand/ide.IP30` on the 6.5.30 media. Also asked for as
the IP30 IDE diagnostics, the `br_intr` command or "Bridge Interrupt Test", "Heart Check Out" or `_hb_wait_for_widgeterr`. It is not in
`root/`; this page was read from the unchanged media file (SHA-256
`19d7a194cb417330475df9a187379404d413c72433cfc97fc9e238f0fe170d69`), an ELF64 big-endian image with no symbol table,
whose text starts at 0xa800000020800000. Addresses below are virtual addresses in that image unless marked physical.
The IRIX 6.5.7 source tree holds the same diagnostic, and the routines below were matched to it. Nothing was run.
The chip itself is on the [HEART page in chips](https://github.com/jamesbraid/chips/blob/main/devices/heart/README.md).

Question: does `ide` expect a Heart widget error (poll for it, clear it or ignore it)?

Yes, in one test. The Bridge interrupt test provokes it with an interrupt vector HEART must refuse, polls for it and
then clears it. Every other time the tests look, a latched error is a fault.

## Registers used

All HEART accesses are 64 bits. Physical addresses (established).

| Address | Register | Bits used here |
|---|---|---|
| 0x0ff10030 | interrupt status (ISR) | 63 HEART exception, 50 timer |
| 0x0ff10040 | cause | 16 widget error |
| 0x0ff10028 | clear ISR | write ones |
| 0x0ff10000 | interrupt mask, processor 0 | one bit per vector |
| 0x18000008 | widget status | 0x60 after masking with 0xffe0 |
| 0x18000010, 0x18000018 | widget error address, upper and lower | must be zero on entry |
| 0x18000040 | widget error command word | write zero clears |
| 0x18000060 | widget error type | 20 interrupt vector warning, 21 interrupt vector error |
| 0x18000068 | widget error mask | 0x300000 for the vector test |

## The check on entry: no error latched

The check-out routine at 0xa8000000208836c4 (established from the code, 0xa800000020883880 to
0xa800000020883ac0) reads the widget identification word, then fails unless the widget status masked with 0xffe0 is
0x60. It reads the ISR, drops bit 50 and fails if anything is left. When bit 63 is set it also prints the cause
register, and when cause bit 16 is set it prints the error type at 0x18000060. It then fails on a non-zero word at
0x18000010 or 0x18000018. So `ide` starts from "no widget error latched" and treats a latched one as a hardware
fault, not something to clear.

## The deliberate wait

The routine at 0xa800000020877818 is the only wait for this error. It is called once, from 0xa8000000208844bc.

1. It reads the ISR up to 255 times, testing bit 63. Bit 63 has to show by the 254th read: a 255th read is counted as
   a time-out even if the bit is set (0xa800000020877844 to 0xa800000020877860).
2. It reads the cause register and requires bit 16 (0x10000). Either failure prints a message and returns 1
   (0xa8000000208778f4 for the time-out).

It polls; no interrupt is taken (processor interrupts are off for the whole test). Established.

## The test that provokes it

The caller is the Bridge interrupt test (0xa800000020883d74, banner "Bridge Interrupt Test"). Established from the
code unless marked. It resets HEART and the Bridge, zeroes HEART's mask 0, writes 0x300000 to the error mask,
writes ones to cause, and on the Bridge writes 0x7f to the interrupt reset register and enables only the
invalid-address interrupt (bit 24). Then for each vector v from 1 to 63:

1. It writes v to the Bridge's host error field (widget offset 0x12c).
2. It stores 0xffffffff, 32 bits, to offset 0x100000 in the Bridge's widget window, a reserved area (physical
   0x10100000 + (port << 24); the port is a variable at 0xa800000020943128, initially 15, which gives 0x1f100000). The Bridge flags an invalid address and
   sends HEART an interrupt packet carrying vector v.
3. For a valid vector (3 to 49 and 51 to 58) HEART must pend ISR bit v. The test arms bit v in mask 0 and, unless
   told not to on the command line, polls the CP0 Cause register for the pin of that vector's level.
4. For a bad vector (1, 2, 50 and 59 to 63) HEART must raise the widget error. The test prints the error type, runs
   the wait above, then requires bit 20 or 21 (0x300000) in the error type. Either bit passes.
5. In both cases the Bridge's interrupt status must have bit 24 set. The test also compares the Bridge's latched
   address with 0x1f100000, but the comparison is mis-parenthesised and can never fail.
6. It resets HEART and the Bridge. For a bad vector it resets twice: clearing the Bridge sends HEART a second packet
   with the same bad vector, which latches the error again. The shipped code does the second reset (established);
   that the hardware behaves this way is inferred from it.

## How it clears the error

The reset routine at 0xa800000020877ccc writes all ones to the error type, zero to the error command word and all
ones to cause, and fails unless cause reads zero. It then writes all ones to clear ISR and fails unless the whole
ISR, timer bit included, reads zero. Then it writes 0x7f to the Bridge's interrupt reset register and fails if
interrupt status has anything but bits 2 and 4 (established).

## Tests in the source that this build does not have

The 6.5.7 source also has a Heart test that stores to the read-only widget identification register and expects a
widget configuration access error, and a Crossbow bad-packet test that expects a link retry error. Both use the same
wait. The shipped image has the label "Heart PIO Access" in its error table but none of those tests' messages, and
the wait has one caller, so neither runs in this build (inferred from the absence).

## What a model must therefore do

- Idle: ISR bit 63 and cause bit 16 clear, error address words zero, widget status 0x60.
- On an interrupt packet with vector 1, 2, 50 or 59 to 63: set type bit 20 or 21, cause bit 16 and, with those bits
  in the error mask, ISR bit 63, visible within 254 reads of the ISR.
- On any other vector: pend the bit, with no error.
- Accept the reset writes above and read back zero.
- In the Bridge: flag invalid address (bit 24) for a store to offset 0x100000 and, when enabled, send the host error
  vector to HEART.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Registers used](#registers-used) |
| reset values | Not applicable: the page records what a diagnostic expects; HEART reset values are on the chips HEART page |
| bring-up sequence | [The test that provokes it](#the-test-that-provokes-it) |
| interrupts | [The test that provokes it](#the-test-that-provokes-it) |
| DMA and descriptor formats | Not applicable: these tests move no DMA |
| byte order | Not applicable: every access is an aligned word or doubleword compared whole |
| error behaviour | [The deliberate wait](#the-deliberate-wait) and [How it clears the error](#how-it-clears-the-error) |
| timing and ordering | [The deliberate wait](#the-deliberate-wait) |
| revision differences | Unknown: whether HEART revisions differ in which vectors they refuse; would be settled by a HEART specification or a run of this test on each revision |
| software expectations | [What a model must therefore do](#what-a-model-must-therefore-do) |
| pixel formats and arithmetic | Not applicable: no pixel data |
| algorithms | Not applicable: none |
| errata and driver workarounds | [The test that provokes it](#the-test-that-provokes-it) (the second reset) |
| board wiring | Not applicable: the test uses no pins; the Bridge port is a variable, initially 15 |

Checklist: complete

## Cold read

Last read at 60f23a3479f1 on 2026-12-28: 7 gaps fixed, 3 hardware-only, 3 model approximations listed below.

Hardware-only: which of type bits 20 and 21 each bad vector sets; whether HEART raises ISR bit 63 for a bad vector
when the error mask bits are clear; whether revisions differ. A HEART specification or a real Octane would settle
them.

Model approximations (QEMU `sgi-origami` at d9d70dba130c, read, not run):

- HEART pends any vector below 64 and never sets type bit 20 or 21, so the first bad vector, 1, would time out.
- The error mask only drives ISR bit 63 for dropped requests (type bits 2 and 3).
- The Bridge model has no region at offset 0x100000, so the store does not set interrupt status bit 24 or send the
  host error packet.

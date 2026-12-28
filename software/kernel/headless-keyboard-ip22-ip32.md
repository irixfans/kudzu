# Indy, Indigo2 and O2 kernels with no PS/2 keyboard or mouse

How the IRIX 6.5 kernels for Indy and Indigo2 (IP22/IP24), Power Indigo2 (IP28) and O2 (IP32, "Moosehead") decide that a keyboard or mouse is absent, and what that does to the console. The PROM side is in chips (`software/firmware/ip22/prom-console-input.md`, `software/firmware/ip32/prom-console-input.md`). Octane and Origin use the IOC3 driver, [a separate page](ip27-ip30-ioc3-pckm-absent-device.md).

Also asked for as: headless boot, no keyboard, keyboard unplugged, `pckm`, `mhpckm`, 8042 or i8042 controller, HPC3 keyboard controller, MACE PS/2, `gfx: no keyboard`, `No kbd/mouse on port`, `Can't issue ID command`, `pckm_kbdexists`, `keyboard_check`, `cn_init`, `console=g`, `nogfxkbd`, `pcmouse_mode`, `/hw/input/keyboard`, `/hw/input/mouse`, `pckb`, `pcms`.

Read from the shipped kernel objects below and the public 6.5.7 source (the two PS/2 drivers, their header, the console driver, the boot-argument parser and the platform debug print). Nothing was run on hardware or in an emulator. Labels follow [AGENTS.md](../../AGENTS.md): established, inferred, unknown. Object addresses are offsets in `.text`.

| Objects | Release | sha256 begins |
|---|---|---|
| `IP22boot/pckm.o`, `cn.o`, `tport.a`, `tportpckbd.a`, `kernel.o` (debug print only) | 6.5.22 | `3a7442daa2e62a34`, `49c7352892f3003e`, `1591be27973c401e`, `237c3bf4c5191201`, `f41fddca9da2e088` |
| `IP28boot/pckm.o`, `cn.o`, `tport.a`, `tportpckbd.a` | 6.5 (June 1998 base discs) | `a434a2aa8e154c7e`, `ef21dadb0415b631`, `e82e6b63e7bc83be`, `60a4f7de68fa80c2` |
| `IP32boot/mhpckm.o`, `cn.o`, `tport.a`, `tportpckbd.a` | 6.5.22 | `7c9fdbbac5e53706`, `d650ec3124e8a38a`, `d425d0985a8bc389`, `1f0ddee0bd24984b` |
| the same four, IP32 | 6.5.30 | `fd0938e2ac2241d2`, `09f9df616ef65391`, `39ccfa3af4314324`, `2087fb7922f26c2f` |

- The IP32 objects of 6.5.22 and 6.5.30 disassemble to the same instructions (compared whole for `mhpckm.o`, `cn.o`, `tport.o` and `pckeyboard.o`; only the file name line differs). Established.
- The 6.5.30 overlay discs carry one IP22 kernel object (`isdnchan.o`), so there is no 6.5.30 keyboard code for IP22 to read. Established.

## Console selection (all four machines)

- The kernel takes `console` from the strings the PROM passes it, the environment first and then the boot arguments, which override. Established (source). It never reads ConsoleIn or ConsoleOut.
- `cn_init` (`cn.o` `0x804` in 6.5.22 IP22 and IP32): first character `g` or `G` means the graphics textport; `d` or `D` followed by exactly `2` the second serial port; any other value (`d`, `d1`) the first serial port; variable not set, graphics. Established (IP28's `cn_init` at `0x834` tests the same characters).
- For graphics it calls `tp_init` (`tport.o` IP22 `0xff8`, IP32 `0x1018`, IP28 `0x1148`). Only when that returns 0 (no graphics driver in the table initialised) does it fall through to the first serial port. Established.
- `tp_init` calls `keyboard_init` (call at `0x11b4` IP22, `0x11d4` IP32, `0x1324` IP28) and never tests the result. A missing keyboard does not move the console to serial. Established.
- So when the PROM has fallen back to serial for lack of a keyboard but left `console` at `g`, a kernel booted from there still opens the graphics textport. Established.
- `keyboard_init` (`pckeyboard.o`) initialises the serial lines and the keyboard port and asks whether a keyboard was found. IP22 and IP28 then print `gfx: no keyboard` through `dprintf`; IP32 prints nothing and records the answer for `keyboard_check`. Established.
- Where the IP22 line goes: to the `symmon` debugger's printf if it is loaded, otherwise to `cmn_err` as a continuation message, because `cn_init` has marked the console initialised by then (`dprintf`, `kernel.o` `0x9538`; source). Established.

## IP22 / IP24 / IP28 (HPC3 keyboard and mouse controller)

- Registers: data port byte at physical `0x1fbd9843`, status and command port byte at `0x1fbd9847` (`_pckm_pollcmd`, `pckm.o` `0xfc8`; IP28 loads the same addresses uncached, `0x900000001fbd9843` and `...9847`). Every write is followed by a read of the boot ROM word at `0x1fc00000` as a write barrier. Established.
- Status bits the driver uses: `0x01` output full, `0x02` input full, `0x20` data is from the mouse, `0x40` timeout, `0x80` parity. Command byte (command `0x60` writes it, `0x20` reads it): `0x01` keyboard interrupt, `0x02` mouse interrupt, `0x10` keyboard disabled, `0x20` mouse disabled. Command `0xd4` sends the next data byte to the mouse. Established.
- One command: wait up to 20834 x 2 us for input-full to clear, write, wait 5 us, then poll status up to 400 times, 50 us apart. A parity error flushes the data byte and resends; a reply `0xfe` resends; a reply `0xff` is ignored. **A timeout bit on the keyboard port returns -1 at once, with no retry**; the mouse port ignores that bit. After 400 polls it resends, 3 sends in all, then returns -1. Established. That is about 20 ms a send and 60 ms a command when nothing answers (inferred from the delay constants).
- `early_pckminit` (`pckm.o` `0x0`) probes once at boot. Keyboard: command byte `0x20` (mouse off), flush, send `0xf5`. On `0xfa`: LEDs off (`0xed 0x00`), scan set 3 (`0xf0 0x03`), `0xfa`, `0xfc 0x14`, `0xfc 0x76`, flush, `0xf4`; a second `0xfa` marks the keyboard present. Anything else leaves it absent. Established.
- Mouse: command byte `0x10`, wait 500 us, flush, send `0xd4 0xf6`. `0xfa` marks it present and sets the resolution (`0xe8 0x03`). Then the interrupt vector is installed and command byte `0x03` written (both interrupts on), whatever was found. Established.
- Keyboard-present flag: `pckm_kbdexists` (`0x112c`) reads it. Established.
- `pckminit` (`0x1ec`) adds `input/keyboard` and `input/mouse` to the hardware graph, present or not. Opening either with no device sends its setup commands, ignores every reply and succeeds, so the open stalls for about 60 ms per command (established for the code, inferred for the time).
- Interrupt path: input-full status with the timeout bit set discards the byte and marks the LED update unneeded. Established.

## IP32 (MACE PS/2 ports)

- Registers: keyboard port at physical `0x1f320000`, mouse port `0x20` above it; each has four 64-bit registers: transmit buffer `+0x00`, receive buffer `+0x08`, control `+0x10`, status `+0x18` (`pckm_attach`, `mhpckm.o` `0x10`). Established.
- Control bits: `0x01` inhibit clock after transmit, `0x02` transmit enable, `0x04` transmit interrupt, `0x08` receive interrupt, `0x10` assert clock. Status bits: `0x01` clock, `0x02` inhibit, `0x04` transmitting, `0x08` transmit buffer empty, `0x10` receive buffer full, `0x20` receiving, `0x40` parity error, `0x80` framing error. Established (header and binary).
- Send (`outb`, `0x1154`): wait while transmitting or receiving (up to 20834 x 2 us, then carry on regardless), write control 0, wait 100 us, write the byte to the transmit buffer, write control `0x12`. Established.
- One command (`_pckm_pollcmd`, `0x11e4`): send, then poll status up to 400 times, 250 us apart, for receive-buffer-full; reply `0xfe` resends; `0xff` is ignored; after 400 polls resend, 3 sends in all, then return -1. **There is no controller timeout bit, so an absent device is only found by the poll count**: about 100 ms a send, 300 ms a command (inferred from the delay constants). Established.
- MACE revision: with bit `0x10` of the ID register at `0x1f310000` clear, the received byte is shifted right one bit and the parity flag supplies bit 7; with it set, a parity error flushes and resends. Established.
- `pckm_attach` finds out which port is which, because either connector takes either device. For port 0 then 1: flush; send `0xf5`; no reply means nothing there (`No kbd/mouse on port %d`, printed only with the boot option `showconfig`); on `0xfa` flush and send `0xf2`. If that is not acknowledged, `Can't issue ID command kbd/mouse port %d` prints unconditionally. Otherwise wait 2.5 ms, read the receive buffer, wait 2.5 ms and read it again: `0xab` then `0x83` is a keyboard, `0x00` then `0x00` a mouse. Wait 200 us between ports. Established.
- The two ID reads do not test receive-buffer-full. A mouse sends one ID byte, so the second read must return the same `0x00` from the emptied buffer (established for the driver; that real MACE holds the last byte is inferred from it).
- Assignment: neither found, keyboard is port 0 and mouse port 1; one found, the other role goes to the other port. Two of a kind: the one on port 1 takes its role and port 0 gets the other one. Established. Such a port then acknowledges the other device's setup commands, so with two mice the kernel records a keyboard (inferred).
- Each port then gets the same keyboard or mouse set-up as IP22, the mouse ending with `0xf4`; each present flag is set only on `0xfa`. The nodes `pckb`, `pcms`, `input/keyboard` and `input/mouse` are created regardless, and the receive interrupt is enabled. Established.
- With both ports empty, attach spends about 1.2 s waiting (four commands), and each later open of an empty port stalls about 300 ms per setup command before succeeding (inferred).
- The textport's receive routine (`tp_rsrv`, `tport.o`) reinstalls its keyboard handler only when `keyboard_check` returns true. Established.
- `nogfxkbd=1` does not change the probe. It changes what the interrupt handler does with a parity or framing error: by default it asks that port to resend (`0xfe`), with the option it re-initialises both ports and prints the status. Established (source).

## A device plugged in later

- A byte `0xaa` on the mouse stream, or `0xaa` or `0xfc` on the keyboard stream, is taken as a device just plugged in and queues a re-initialisation, on IP22 and IP32. Established.
- The re-initialisation sends the setup commands but never sets the present flag. A keyboard plugged into a machine that booted without one therefore stays "absent" to `pckm_kbdexists` until reboot, although its bytes are delivered. Established.

## Mouse type and presence, as seen from a process

- The mouse set-up (`default_ms_setting`, IP22 `0x1300`, IP32 `0x14f0`; 6.5.22 and 6.5.30, not in the 6.5.7 source) runs only for a mouse that acknowledged. It sends `0xe8 0x03 0xf4`, then follows the kernel tunable `pcmouse_mode`: 0 sends `0xf6 0xe6 0xf3 0x64 0xe8 0x03 0xf4`; 1 sends `0xf3` with 200, 100, 80 and expects ID 3; 2 sends 200, 200, 80 and expects ID 4, falling back to mode 1 and then to 0. Established. The tunable defaults to 0, range 0 to 2 (6.5.30 `/var/sysgen/mtune/kernel`). Established.
- No request reports presence. A stream control message asking the keyboard type (first byte `0xde`) is always answered `0x83`, and the mouse-type ioctl (on the mouse node, command top byte `0x12`) returns the type byte, which is 0 both for a plain mouse and for none. Established (IP22 6.5.22 and IP32 6.5.30 `pckm_wput`).
- On the 6.5 base discs the IP28 driver probes with the same bytes as the IP22 one, with the same registers and the same `keyboard_init`; neither has the mouse-type set-up, which came in a later release. Established.

## Mouse without keyboard, keyboard without mouse

The two present flags are separate and nothing ties them together. A missing keyboard does not hide the mouse node; a missing mouse does not stop the textport. Only the keyboard's absence is reported at boot without `showconfig`, and only by the IP22 and IP28 debug line. Established.

## What stays unknown

- What the real HPC3 controller returns for a keyboard or mouse that is not connected: the timeout bit, output-full with `0xff`, or nothing. The driver copes with all three and no held manual or capture says which; a status read on an Indy or Indigo2 with the port empty would settle it.
- What real MACE shows on an empty port besides receive-buffer-full never setting, including whether the transmit bit ever clears. The MACE specification describes no timeout; status reads on an O2 with the port empty would settle it.
- Whether the 6.5.22 IP28 driver differs from the 6.5 base one, for instance by gaining the mouse-type set-up. Reading `IP28boot/pckm.o` from the 6.5.22 overlay discs would settle it.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [HPC3 registers](#ip22--ip24--ip28-hpc3-keyboard-and-mouse-controller) and [MACE registers](#ip32-mace-ps2-ports) |
| reset values | Not applicable: kernel behaviour; both drivers write the control or command byte before relying on it |
| bring-up sequence | [HPC3 probe](#ip22--ip24--ip28-hpc3-keyboard-and-mouse-controller) and [MACE probe](#ip32-mace-ps2-ports) |
| interrupts | [A device plugged in later](#a-device-plugged-in-later) |
| DMA and descriptor formats | Not applicable: both controllers move one byte at a time |
| byte order | Not applicable: byte-wide data; the MACE revision shift is under [MACE PS/2 ports](#ip32-mace-ps2-ports) |
| error behaviour | [MACE PS/2 ports](#ip32-mace-ps2-ports) |
| timing and ordering | [MACE PS/2 ports](#ip32-mace-ps2-ports) |
| revision differences | [Mouse type and presence](#mouse-type-and-presence-as-seen-from-a-process) |
| software expectations | [Console selection](#console-selection-all-four-machines) |
| errata and driver workarounds | [MACE PS/2 ports](#ip32-mace-ps2-ports) |
| board wiring | [MACE port assignment](#ip32-mace-ps2-ports) |

Not applicable (algorithms, pixel formats and arithmetic): a keyboard probe computes nothing device-specific.

Checklist: complete

## Cold read

Last read at a2969b8c830e on 2026-12-28: 9 gaps fixed, 2 hardware-only, 2 model approximations listed below. Read against
QEMU `sgi-origami` at 0adb7c17ae11.

- The O2 model (`sgi-mace-ps2`) always attaches a keyboard to port 0 and a mouse to port 1, with no way to leave a port empty or swap them, so none of the absent-device paths above can run.
- QEMU has no IP22, IP24 or IP28 keyboard controller model.

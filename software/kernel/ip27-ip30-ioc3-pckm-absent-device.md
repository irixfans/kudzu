# IOC3 keyboard and mouse driver with nothing attached (IP27 and IP30 kernels)

What the IRIX 6.5 IOC3 PS/2 keyboard and mouse driver (`ioc3_pckm.o`, also called `pckm`, behind the `pckb` and `pcms`
devices) does when a port has no device: the probe, the retry budget, what it records, what later traffic it still sends,
and what the textport and console make of it. The consumer is an emulator that wants a headless Octane (IP30), Origin 200
or Origin 2000 (IP27) to behave as the real kernel expects ("no keyboard found", serial console or graphics without input).
The PROM, which picks the console before the kernel runs, is covered in chips `software/firmware/ip27/prom-console-input.md`
and `software/firmware/ip30/prom-console-input.md`.

**Established**, **inferred** and **unknown** are as in [AGENTS.md](../../AGENTS.md). Nothing here is an observation of real
hardware.

Read from `ioc3_pckm.o` in `IP27boot` and `IP30boot` of 6.5.22 and 6.5.30 (the four disassemble alike apart from three
gp-relative offsets between IP27 and IP30), the textport objects `tport.a` and `tportpckbd.a`, the console object `cn.o`,
and the public IRIX 6.5.7 source. The shipped driver is newer than that source: it accepts wheel-mouse identities, resets
a mouse on close, and reaches the console through a registration table. Where they differ, the objects win. Addresses are
`.text` offsets in the 6.5.22 IP30 object named.

## Which IOC3s get the driver

`pckm_attach` (`0x5c`) returns at once, having touched no register, unless the IOC3's keyboard/mouse sub-device is enabled
(`ioc3_subdev_enabled`, sub-device 3). On such a board there are no `pckb` or `pcms` vertices and no interrupt, and the
kernel behaves as with no keyboard at all. Established. An IOC3 with no platform hint has every sub-device enabled.

| IOC3 | Keyboard/mouse | Rating |
|---|---|---|
| Octane BaseIO | enabled | established (source) |
| Origin 200 base I/O | enabled | established (source) |
| Origin 2000 IO6 | enabled only on the variant with keyboard connectors, part number `030-0734-` | established (`io6.o` `io6_vmc` `0x40`: mask `0xb7`, or `0xbf` for that part) |
| Origin MediaIO, IOC3 in slot 6 | enabled | established (`mio.o` `mio_vmc` `0x20`: mask `0x7a`) |

## Registers

Offsets in the IOC3 register block (chips `devices/ioc3/`). All accesses are 32-bit words.

| Offset | Role | Bits the driver uses |
|---|---|---|
| `0x1c` | IOC3 interrupt status | bit 22, keyboard and mouse; write 1 to acknowledge |
| `0x9c` | keyboard and mouse control and status | attach stores `0xc00000` (clamp after three characters, both ports). Bits 0 and 1: transmit pending, keyboard and mouse. Bits 16 and 17: port timeout. Bits 18 and 19: timeout interrupt enable. Bits 7 and 11: pull clock low |
| `0xa0`, `0xa4` | port 0 (keyboard), port 1 (mouse) receive | bits 31, 30, 29 mark the bytes at 23:16, 15:8, 7:0 valid, oldest at 23:16; bits 26, 25, 24 are their framing or parity errors; bit 28 overflow; bit 27 source (1 mouse). A read empties the register |
| `0xa8`, `0xac` | port 0, port 1 transmit | low byte is sent |

Established (source; `pckm_pollcmd` `0x1810`, `pckm_sendok` `0x1ba8`, `pckm_intr_lock` `0x16cc`).

Byte order: the CPU reads and writes whole big-endian words, and the receive fields above are bit numbers in that word.
The driver moves no DMA: every byte goes through these registers. Established.

## Probe with nothing attached

| Step | Driver action | Absent device | Rating |
|---|---|---|---|
| Wait for transmit idle (`pckm_sendok`) | read `0x9c` while the port's pending bit is set, at most 250 reads 50 us apart, then write anyway | a bit that never clears costs 12.5 ms per byte and nothing else | established |
| Send (`pckm_pollcmd`) | write the byte to `0xa8` or `0xac`, then up to 250 times wait 50 us and read `0xa0` or `0xa4`, stopping at the first read with any of bits 31:29 | the last read is returned after 12.5 ms | established |
| Identify (`check_port`, `0x1fe4`) | one flushing read, send `0xf2`, then up to 3 passes over the valid, error-free bytes. If nothing identified the port: after an acknowledge wait 300 ms and read again, otherwise flush and resend `0xf2` | four `0xf2` writes and about 50 ms per port; returns ENODEV (19) | established |
| `set_ports` (`0x1e84`) | identify port 0, then port 1. After an acknowledge `0xfa`: `0xab` then `0x83`, or `0x47` then `0x53`, is a keyboard; `0x00`, `0x03` or `0x04` is a mouse | both stay ENODEV and the board records "default ports" (keyboard 0, mouse 1) for hot plug | established |
| Keyboard set-up | only if a keyboard answered: `0xf5`, defaults, `0xf4` | skipped; the port is not marked existing | established |
| Mouse set-up | only if a mouse answered: `0xf6`, then resolution, sample rate and wheel detection | skipped | established |
| Vertices | `pckb` and `pcms` are added either way, on the port the other device did not claim (keyboard 0 and mouse 1 with neither) | both exist | established |
| Messages | on the console IOC3 with `showconfig` set, "no keyboard found" and "no mouse found" | printed | established |

Nothing measures elapsed time, so an emulator that never raises a valid bit only has to let the polls run out.

## Traffic after the probe

The vertices stay usable, so an absent port still sees writes. The driver does not wait for an answer to succeed.

| Operation | With nothing attached | Rating |
|---|---|---|
| open `pckb` or `pcms` | succeeds (once ioconfig has given a unit number) and sends nothing | established (`pckm_open` `0x590`) |
| close either | unless this port is the recorded mouse port, runs the keyboard defaults: `0xed`, LED byte, `0xf0`, `0x03`, `0xfa`, `0xfc`, `0x14`, `0xfc`, `0x76`, `0xf4`, about 125 ms of timeouts. A recorded mouse port gets `0xff` instead | established (`pckm_close` `0x8c0`) |
| write reinit or LED bytes | dropped when the port's device is ENODEV; the byte `0xfa` (enable key repeat) sends its six commands regardless | established (`pckm_wput` `0x9a4`) |
| keyboard type query (`M_CTL` `0xde`) | answers 19 (ENODEV) | established |
| set LEDs, bell, textport key handler | return without touching hardware | established (`0x1928`, `0x1964`, `0x19a8`) |

## Interrupts

Attach masks IOC3 interrupt bit 22, connects the handler, acknowledges the bit, sets `0x9c` bit 18 or 19 only for a port
that exists, and unmasks. So an empty board raises nothing. The handler (`pckm_intr_lock`) first handles a stuck port
(timeout bit and its enable both set: warn, pull that clock low for 1600 us, clear the pull and the enable), then drains
both receive registers until neither shows a valid bit, acknowledges bit 22 and unmasks. Established.

## Hot plug

`valid_data` (`0x1ce8`) treats a valid byte on a port not marked existing as a new device and calls `pckm_restart`
(`0x2320`), which identifies the port again. A keyboard or mouse found this way is set up and marked existing. If the board
came up with neither, a keyboard is taken only on port 0 and a mouse only on port 1; the other way round logs an alert and
installs nothing. If identification fails, the driver still enables that port's timeout interrupt and marks the port as
already named to ioconfig. Established.

The byte that starts this is, inferred, the self-test result (`0xaa`) a PS/2 device sends at power-up: the source expects
one on plug-in, and it arrives through the ordinary receive interrupt.

## Errors

A valid byte with its error bit set, on an existing port, is answered with resend (`0xfe`), at most three times, then
dropped. On a port not marked existing it takes the hot-plug path instead. Parity counters are declared but the driver does
not branch on them. An empty port needs no error reporting for the kernel to conclude it is empty: silence is enough.
Established.

## Textport and console

- `pckm_kbdexists` (`cn.o` `0x10d8`) calls the routine the driver registered (`ioc3_pckm_kbdexists`, `0x18ec`). It returns
  0 before attach, when no keyboard was identified, or when it did not come up. Established.
- Nothing queries the mouse. The `pcms` vertex reads no data. Established.
- The textport starts without a keyboard. `tp_init` (`tport.a`, `0xfc8`) requires `console` unset or starting `g` or `G`,
  `gfx` starting `a`, and a graphics board that initialises; it never tests the keyboard result. Established.
- `keyboard_init` notes a missing keyboard, and `tp_rsrv` then asks `keyboard_check` (`tportpckbd.a`) on each service until
  `pckm_kbdexists` succeeds, once, and hooks the key handler. Established. Inferred: since the console is set up before the
  PCI drivers attach, a present keyboard is normally picked up this way too.
- Keyboard absence never moves the console to serial. `cn_init` picks serial only when `console` says so or the textport
  fails to start (established, source). So a boot the PROM kept on graphics stays on a textport with no input, and a boot
  the PROM moved to `console=d` stays serial.

## What this asks of an emulator

- An empty port: transmit writes are accepted and lost, receive reads return 0, `0x9c` bits 0, 1, 16 and 17 read 0, no
  interrupt. The kernel accepts that. A transmit-pending bit stuck at 1 is also tolerated, at 12.5 ms per byte.
- `0x9c` must read back the control bits last written: the driver sets the timeout enables and the clock pull bits by
  reading, changing and rewriting it, so a zero read would drop the clamp bits.
- An empty port must not queue a reply later: any valid byte runs the hot-plug path.
- The IP30 PROM's power-on test also needs bits 7 and 11 clear after writing `0xc00000` (chips `ip30/prom-console-input.md`),
  and with `console` starting `g` and no `nogfxkbd=1` it reports a missing keyboard.

## Unknowns

1. Whether the real transmit-pending bit clears, and whether a timeout bit sets, when nothing drives the clock. A read of
   `0x9c` around a transmit on a real Octane with the keyboard unplugged would settle it.
2. What `0xa0` and `0xa4` read on an unplugged port (zero is all the software tolerates without acting; line noise could set
   error bits). The same session would settle it.
3. Reset values of `0x9c` to `0xac`. No driver reads them before writing; a read on real hardware before the PROM's first
   write would settle it.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Registers](#registers) |
| reset values | unknown: would be settled by a register read before firmware writes; see [Unknowns](#unknowns) |
| bring-up sequence | [Probe with nothing attached](#probe-with-nothing-attached) |
| interrupts | [Interrupts](#interrupts) |
| DMA and descriptor formats | Not applicable: the keyboard and mouse ports move bytes through registers only |
| byte order | [Registers](#registers) |
| error behaviour | [Errors](#errors) |
| timing and ordering | [Probe with nothing attached](#probe-with-nothing-attached) |
| revision differences | Not applicable: the driver reads no chip revision, and the 6.5.22 and 6.5.30 code is the same |
| software expectations | [What this asks of an emulator](#what-this-asks-of-an-emulator) |
| pixel formats and arithmetic | Not applicable: no pixel or arithmetic data |
| algorithms | [Probe with nothing attached](#probe-with-nothing-attached) |
| errata and driver workarounds | [Interrupts](#interrupts) |
| board wiring | [Which IOC3s get the driver](#which-ioc3s-get-the-driver) |

Checklist: complete

## Cold read

Last read at 60f23a3 on 2026-12-28, against the QEMU `sgi-origami` model at `d9d70dba130c`: 1 gap fixed (the control
read-back), 3 hardware-only (the [unknowns](#unknowns)), 2 model approximations listed below.

- The model cannot empty one port of a wired board: both PS/2 devices are always attached and answer identify. Only a
  board population without PS/2 ports is empty, and then both ports are, with each transmit logged as unimplemented.
- The model never sets a timeout bit, so the driver's stuck-port recovery cannot run.

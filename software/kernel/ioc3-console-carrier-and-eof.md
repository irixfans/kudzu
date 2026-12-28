# IOC3 serial console: where carrier comes from, when a tty read returns end-of-file

What the IRIX IOC3 serial driver reads for carrier (DCD) and clear-to-send, when it reads them, which port and device node the console is, and what makes a tty read return zero bytes. It started from a spin captured on a single-CPU emulated Origin 200 after "Starting failsoftd": about 31 times a second a process did `read(0)`, got end-of-file at once, did one `write(1, buf, 61)` and repeated, with no IOC3 register traffic in the loop.

Also asked for as: carrier detect, DCD, CTS, `ioc3_query_DCD`, `ioc3_query_CTS`, `ioc3_serial_intr`, shadow register `0xd0` / `0xec`, `SHADOW_DCD`, `SHADOW_CTS`, `SIO_DCD`, `sio_dDCD`, `sio_coff`, `SSCR_RX_RING_DCD`, `M_HANGUP`, `STRHUP`, `CLOCAL`, `console=d`, `/dev/console`, `cn` driver, ttyd, ttym, ttyf, getty, failsoftd, `mrmkfsrc`, "Make new file system", EOF on fd 0.

Labels are as in [AGENTS.md](../../AGENTS.md). "Source" below is the public 6.5.7 source; the binaries are `6.5.30/unix.IP27` unless another is named. The whole chip is in the [IOC3 page of chips](https://github.com/jamesbraid/chips/blob/main/devices/ioc3/README.md).

## Carrier and clear-to-send bits

The driver reads both from a 32-bit per-port status mirror, called the shadow register: serial register `0xd0` for port A, `0xec` for port B. Carrier is bit 23 (`0x800000`), clear-to-send bit 20 (`0x100000`). It does not read the 16550's byte-wide modem status register for either. **Established** (source and binary).

- `ioc3_query_DCD` (`0xc000000000178acc`, 260 bytes) loads the shadow through the port control block's word at +24 and ANDs it with `0x800000` (`0x178b30`, `0x178b8c` to `0x178b94`). `ioc3_query_CTS` (`0xc000000000178bd0`) does the same with bit 20. For the console port the load is bracketed by the console-lock hook (see [ip27-driver-attach-interrupts.md](ip27-driver-attach-interrupts.md)). **Established.**
- When the driver attaches, its port initialisation clears the 16550 modem control register and stores 0 in the shadow. Raising DTR or RTS is a read-modify-write of the shadow (bits 24 and 25) followed by the modem-control byte. The driver never writes the DCD or CTS bits. **Established** (source).

## When carrier is read

The serial upper layer keeps one carrier flag per port, `SIO_DCD`. `sio_start_rx` loads it by asking the lower layer for DCD and CTS. That runs on the first open and again whenever the line configuration changes speed, character size, parity, stop bits, `CLOCAL` or hardware flow control. Between those, it changes only on a carrier notification: reads, writes and `select` never touch the chip for it. **Established** (source).

`sio_start_rx` asks for carrier-change notification only on an open (or opening) line with `CLOCAL` clear. For a line that has `CLOCAL` clear, a blocking open with no carrier sleeps until `SIO_DCD` is set; an open with `O_NDELAY` or `O_NONBLOCK` returns without waiting. **Established** (source). Clear-to-send changes are not requested on an IOC3, because the driver reports that the chip does hardware flow control itself. **Established** (source).

## Carrier change interrupt and ring record

Requesting the notification enables interrupt bit 4 (port A) or 13 (port B) in the IOC3 serial interrupt register, sets bit 18 of the port's control register (`SSCR_RX_RING_DCD`, post a receive record when carrier changes) and turns ring DMA on. **Established** (source).

The driver handles the two directions differently:

- **Carrier rose.** `ioc3_serial_intr` (`0xc000000000175f04`) acknowledges the bit, reads the shadow, finds bit 23 set and calls the upper layer with "on", which wakes a sleeping open. **Established** (source and binary).
- **Carrier fell.** The interrupt handler finds bit 23 clear and only sets a flag in the port record. The drop is reported later, by the receive-ring reader, when it reaches a record whose status byte has modem-state-valid (bit 6, `0x40`) set and carrier (bit 5, `0x20`) clear. Data ahead of that record is returned first. **Established** (source; the handler half also in the binary).

So a chip, or a model of one, that raises the interrupt on a drop but posts no such record never hangs the line up, and one that posts the record without the interrupt is ignored too. **Established** as what the driver needs. When real silicon posts the record (at once, or when the receive timer runs out) is **unknown**; an IOC3 specification would settle it.

## Which port and node the console is

The console is serial port A of the console IOC3, and `/dev/console` reaches it through its direct node, `ttyd1`:

- With the `console` variable set to anything that does not start with `g`, the IP27 console driver uses serial console 1; unset or `g` means the graphics textport. `/dev/console` is that driver (`cn`), which opens console 1 once and forwards reads and writes to it. **Established** (source).
- `get_cons_dev(1)` (`0xc00000000017e1e8`) returns the device the IOC3 serial attach saved for port A, which is its `d` node. The `m` and `f` nodes (`ttym1`, `ttyf1`) are separate. **Established** (source; the routine is in the 6.5.22 and 6.5.30 binaries).
- The direct node keeps the default line settings, which include `CLOCAL`: `def_stty_ld` holds control flags `0xc3d` in both 6.5.22 and 6.5.30 (`0xc000000001436820` and `0xc0000000014373d0`, third word), and bit `0x800` is `CLOCAL`. `init`'s own defaults include it too, and `init` keeps the current control flags when it sets up `/dev/console` itself. **Established** (binary, source).

So on a default console the carrier bit is read and stored but never watched, and a low DCD neither blocks the open nor hangs the line up. It would matter only if `ioctl.syscon` or `stty` cleared `CLOCAL`, or for a getty on `ttym1` or `ttyf1`.

## When a tty read returns zero bytes

A read with nothing queued returns 0 at once, without touching the chip, in these cases (**established**, source):

- **The stream has been hung up.** `M_HANGUP` sets `STRHUP` at the stream head, sends `SIGHUP` to the controlling session, and from then on reads return 0 and writes fail with `EIO`. A new open of that stream clears it. Opening `/dev/console` again does not reopen the serial stream while `cn` still holds it.
- **Non-canonical mode with `VMIN` 0 and `VTIME` 0.** The line discipline tells the stream head not to wait.
- **`O_NDELAY` set on the descriptor.** A tty read returns 0, where `O_NONBLOCK` returns `EAGAIN`.

A descriptor that is not a tty, such as the null device or a file at its end, also reads 0, so a register trace cannot tell these apart.

For carrier, the serial layer hangs a line up only through `sio_coff`, which sends `M_HANGUP` only when `CLOCAL` is clear and the port is open. It runs on a reported carrier drop (only if `SIO_DCD` was set before) or when the speed is set to `B0`. A carrier bit that reads 0 all the time therefore cannot produce end-of-file: `SIO_DCD` is never set, so there is no drop, and a blocking open of a modem node just sleeps. **Established** (source).

## The captured loop

The write length identifies the likely program. The miniroot's `mrmkfsrc` script, run by `mrmountrc` when it cannot mount the root partition, loops on `echo` then `read`. Its prompt, `Make new file system on /dev/dsk/dks0d1s0 [yes/no/sh/help]: ` after a newline, is exactly 61 bytes, and so is the same prompt for `/dev/dsk/realroot`. An empty answer, which is what end-of-file gives, prints a help text and asks again, and nothing checks for end-of-file. `setsid` starts the script with its descriptors on `/dev/console`. **Inferred**: the run did not record a program name, the script also runs `cat` for the help text each pass, which the capture summary does not mention, and the script read here is the 6.5.7 one.

`failsoftd` is not the reader: it is a kernel thread and makes no `read` or `write` calls (**inferred**, from the name appearing in the 6.5.30 kernel and nowhere as a program). The same capture saw about 32,000 reads of the hub real-time counter per 1.2 s in the loop, which fits time-keeping under a fast spin.

Why the read returned 0 on that run is **unknown**. A write to a live IOC3 console moves the transmit producer index with a register write, so a loop with no IOC3 traffic was not printing to the port: the write failed or went elsewhere (**inferred**). The emulator's authors reported that a boot got past the loop once the shadow mirrored the UART lines; the carrier path above does not explain that on a `CLOCAL` console. Settled by reproducing the loop and recording the process's open files, their line settings (`stty -a`) and the value `write` returns.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Carrier and clear-to-send bits](#carrier-and-clear-to-send-bits) |
| reset values | Unknown: what the carrier bit reads after reset with nothing driving the pin; settled by an IOC3 specification or the board schematics |
| bring-up sequence | [Carrier and clear-to-send bits](#carrier-and-clear-to-send-bits) and [When carrier is read](#when-carrier-is-read) |
| interrupts | [Carrier change interrupt and ring record](#carrier-change-interrupt-and-ring-record) |
| DMA and descriptor formats | [Carrier change interrupt and ring record](#carrier-change-interrupt-and-ring-record) |
| byte order | Not applicable: the carrier bits are bits of one 32-bit register word; ring entry byte layout is in the chips IOC3 page |
| error behaviour | [When a tty read returns zero bytes](#when-a-tty-read-returns-zero-bytes) |
| timing and ordering | Unknown: when the chip posts the carrier-change record relative to the interrupt; settled by an IOC3 specification |
| revision differences | Unknown: whether IOC3 silicon revisions differ here (the console defaults are the same in 6.5.22 and 6.5.30); settled by an IOC3 specification |
| software expectations | [Which port and node the console is](#which-port-and-node-the-console-is) |
| pixel formats and arithmetic | Not applicable: serial line state only |
| algorithms | [When carrier is read](#when-carrier-is-read) |
| errata and driver workarounds | Not applicable: no workaround is specific to carrier; the console lock bracket is in [ip27-driver-attach-interrupts.md](ip27-driver-attach-interrupts.md) |
| board wiring | Unknown: what drives the port A DCD and CTS pins on each board; settled by board schematics |

## Cold read

Last read at 60f23a3479f1 on 2026-12-28: 6 gaps fixed, 4 hardware-only, listed below.

Fixed: which node `/dev/console` opens and whether it watches carrier; what a carrier drop needs besides the interrupt; the other ways a read returns 0; that a constant-zero carrier bit cannot hang a line up; which program writes 61 bytes; whether clear-to-send changes are requested.

Hardware-only:

- The carrier bit after reset with the pin undriven.
- When the chip posts the carrier-change record.
- Differences between IOC3 revisions.
- What drives DCD and CTS on each board.

The QEMU model (`sgi-origami`, `d9d70dba130c`) takes the shadow's carrier from the 16550's modem status, which is set out of reset, and never raises the carrier-change interrupt, so it cannot report a drop. Its manual page says so.

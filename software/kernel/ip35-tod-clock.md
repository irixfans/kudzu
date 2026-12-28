# IP35: the kernel's time-of-day clock reader and writer

How IRIX drives the battery-backed time-of-day clock (TOD chip, real-time clock or RTC, the Timekeeper NVRAM) on
Origin 3000, Onyx 3000, Origin 300, Origin 350, Fuel and Tezro: the routines `rtodc` and `wtodc`, the M48T35 and
DS1386/DS1286 register layouts, the layout probe and the year base. This is not the Hub's real-time counter, which
drives the kernel's clock ticks and is a different thing.

Scope. IRIX 6.5.30 `unix.IP35` (registry entry `6.5.30/unix.IP35`: kernel image, role shared-kernel, n64, linked with
symbols, 13,104,040 bytes, 15,130 functions, SHA-256
`412a1aae553a348376bc30cacbaf65044de1745d30222f02ec5f88297dcb1dfa`): `rtodc` (0xc00000000006a438, 1324 bytes), `wtodc`
(0xc00000000006a964, 1060 bytes), `init_timebase` (0xc0000000000679e4, 332 bytes). The cached register base is at
gp+5472 and the cached layout word at gp+5480. 6.5.22 `unix.IP35` has the same instruction sequences in `rtodc`
(0xc00000000006a628) and `wtodc` (0xc00000000006ab54). Labels follow [AGENTS.md](../../AGENTS.md): established,
inferred, unknown.

## Finding the clock

Established:

- On first use `rtodc` takes the console record of the master node's KLCONFIG header (`ch_cons_info`; the header word
  at offset 0x10 gives its place). The record's word at 8 points at the console IOC's PCI configuration space and the
  word at 0x10 is its register base. It does not search for an IOC.
- The PCI id word there (device in the high half, vendor `0x10a9` in the low half) picks the path: `0x000310a9` (IOC3)
  probes the layout; `0x100a10a9` (IOC4) takes layout 1 without probing.
- The clock window starts `0x80000` above the register base, on both chips.
- The probe writes 0 to byte `0xb`, `0xff` to byte 6 and `0x80` to byte `0xb`, then reads byte 6. `0xff` means layout
  1, anything else layout 2. Bytes 6 and `0xb` are not restored, so on a layout 1 part two NVRAM cells are overwritten.
- Any other PCI id leaves the layout word 0. `rtodc` prints `Unknown time of day part detected` at warning level
  (`CE_WARN`, which returns) and then decodes six stack words it never wrote. `wtodc` writes nothing. The base is cached
  by then, so no later call probes again.

On an I-brick the IOC is the IO7's IOC3 (108-0264-004 printed p. 2-5; 007-4311-002 Figure 3-12, printed p. 29, puts
"TOD/NVRAM" beside Ethernet and serial), so the kernel probes there. The IOC4 shortcut applies to the Origin 350 and
Tezro boards. Established.

## Registers

One byte per access (`lbu`, `sb`), BCD in every time field. Offsets are from the clock window. Established: offsets and
write order from `rtodc` and `wtodc`; the part names from the IRIX 6.5.7m SN clock code, which the binary's offsets
match.

| Field | Layout 1 (M48T35) | Layout 2 (DS1386; DS1286 map) |
|---|---|---|
| control | `0x7ff8` | `0xb` |
| seconds | `0x7ff9` | 1 |
| minutes | `0x7ffa` | 2 |
| hours | `0x7ffb` | 4 |
| day of week | `0x7ffc` | 6 (probe only) |
| date | `0x7ffd` | 8 |
| month | `0x7ffe` | 9 |
| year | `0x7fff` | `0xa` |

The kernel depends on no reset value: it reads whatever the battery kept.

## Reading

Established. Layout 1: write `0x40` to control, read seconds, minutes, hours, date, month and year, write 0. Layout 2:
write 0 to control, read the same six, write `0x80`. Each byte is read twice (once for each nibble), so a read must have
no side effect. The day of week is not read. `rtodc` itself raises no interrupt level and takes no lock around the sequence.

Decoding is `(byte >> 4) * 10 + (byte & 0xf)` with no masking, so a flag bit left set in a time byte (the M48T35
stop bit is bit 7 of seconds) makes the value too large and takes the range-check path below.

## Writing

Established. `wtodc` takes `time` as unsigned 32 bits, converts it to calendar fields, and raises `splprof` around the
chip writes.

- Layout 1: `0x80` to control; seconds, minutes, hours; 0 to day of week; date, month, year; 0 to control.
- Layout 2: 0 to control; seconds, minutes, hours, date, month, year; `0x80` to control.

It writes no century. On the M48T35 the 0 in the day-of-week byte also clears that byte's flag bits. On a DS1744-style
part, whose control byte holds the century in bits 5 to 0, the final 0 sets century 00.

## Year base, range and arithmetic

Established:

- The year base is **1968**: `rtodc` adds `0x7b0` to the two-digit year and `wtodc` subtracts it, in both layouts. The
  chip can express 1968 to 2067.
- Leap years use the 4/100/400 rule on the full year. There is no leap-cycle record in NVRAM and no February 29
  fix-up; the IP27 kernel, which counts from 1970, has both (`rtodc` 0xc0000000000487b0 reads NVRAM byte `0x3883`).
- `rtodc` returns seconds since 1970 as a sign-extended 32-bit value, so dates from 19 January 2038 come back negative.
  It adds no years before 1970, so a chip year of 1968 or 1969 is summed as if it were 1970.
- Only upper limits are checked: seconds 59, minutes 59, hours 23, date 31, month 12. Zero date or month passes, so an
  all-zero clock is not rejected.
- A field over its limit prints `rtodc: preposterous time in tod chip`, substitutes 18 May 1998 00:00:00, and writes it
  to the chip through `wtodc`. `time` is put back afterwards; the caller gets the substitute as the return value.

## When the kernel reads and writes

Established (direct calls in the 6.5.30 image):

- `init_timebase` sets `time` from `rtodc`, spins for two seconds of the Hub real-time counter, reads again and warns
  `System time-of-day chip is not advancing` if the value has not changed.
- `onesec_maint`, when `time` is a multiple of 32 seconds and the clock has been set up: if no recent `adjtime` is in
  force it calls `chktimedrift`, which slews `time` when the chip differs by more than 2 seconds; otherwise, if
  `adjtime` was used since the last chip write, it calls `wtodc`.
- `settimeofday` and `stime` call `wtodc` after `settime`, on the clock processor. `mdboot` calls `wtodc` on every
  reboot or halt.
- `exit_dump_mode` reloads `time` from the chip. The XFS mount (`xfs_cmountfs`), the RPC setup (`krpc_init`) and UDF
  (`udf_init`) read it too; [2106-core-time.md](2106-core-time.md) has what they do with it.

No interrupt comes from the clock chip and no DMA touches it. Apart from the two-second check there are no delays or
polls.

## The PROM disagrees about the year

The IP35 I/O PROM monitor uses the same probe and layouts but counts the year from 1970, and never writes the clock,
so a date IRIX sets reads two years later in the monitor
([the PROM side in chips](https://github.com/jamesbraid/chips/blob/main/software/firmware/ip35/prom-tod-clock.md)).
Established.

## Unknown

- The part on a real I-brick IO7, and so which layout it answers to. No kernel, PROM, manual or board list found names
  it. Layout 1 is likelier: the IO7 test's NVRAM range `0x7fd1` to `0x7ff7` (108-0264-004 printed p. 2-7) stops just
  below the layout 1 control byte (inferred, weak). A board photograph or parts list would settle it. Reading byte 6 on
  a machine is not a safe test, because the probe writes.
- What a DS1744-style part on the IOC4 boards does with day of week 00, which `wtodc` writes and the datasheet does not
  allow. A set followed by a read on an identified part would settle it.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Registers](#registers) |
| reset values | Not applicable: the part is battery-backed and the kernel depends on no reset value |
| bring-up sequence | [Finding the clock](#finding-the-clock) |
| interrupts | [None](#when-the-kernel-reads-and-writes) |
| DMA and descriptor formats | Not applicable: byte accesses only, no DMA |
| byte order | [Byte accesses, BCD fields](#registers) |
| error behaviour | [Unknown part](#finding-the-clock) and [range checks](#year-base-range-and-arithmetic) |
| timing and ordering | [Read](#reading), [write](#writing) and [advance check](#when-the-kernel-reads-and-writes) |
| revision differences | 6.5.22 matches 6.5.30 (scope above); [IP27](#year-base-range-and-arithmetic) and [the PROM](#the-prom-disagrees-about-the-year) differ |
| software expectations | [When the kernel reads and writes](#when-the-kernel-reads-and-writes) |
| errata and driver workarounds | [IOC4 takes layout 1 unprobed](#finding-the-clock); [1998 substitute date](#year-base-range-and-arithmetic) |
| board wiring | [IOC byte bus, offset 0x80000](#finding-the-clock) |

Not applicable (algorithms, pixel formats and arithmetic): calendar arithmetic only, covered in
[Year base, range and arithmetic](#year-base-range-and-arithmetic).

Checklist: complete

## Cold read

Last read at 15fb1f9a85ac on 2026-12-28: 10 gaps fixed, 2 hardware-only, 1 model gap listed below.

- Hardware only: the IO7 clock part, and what an IOC4 board's part does with day of week 00.
- QEMU's `ds1744` model (`hw/rtc/ds1742.c` at sgi-origami bd78d032e02e) rejects a whole clock write whose day of week is 0,
  as logged `invalid calendar write`. `wtodc` always writes 0 there, so on the IOC4 machines a date set from IRIX is
  dropped. Read in the code, not run. The `m48t35` model accepts it.

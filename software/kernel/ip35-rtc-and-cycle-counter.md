# IP35: how the kernel reads the real-time counter's period and exposes the cycle counter

Scope. The IRIX 6.5.30 and 6.5.22 `unix.IP35` kernels (linked, symbols present). Addresses are kernel virtual addresses in 6.5.30
unless a release is named. Labels follow [AGENTS.md](../../AGENTS.md): established, inferred, unknown.

Also searched as: real-time counter, RTC, hubticks, PI_RT_COUNT, LB_RT_LOCAL_CTRL, `rtc_resolution`, `timer_unit`, `timer_freq`,
cycle counter, SGI_QUERY_CYCLECNTR (syssgi 13), SGI_CYCLECNTR_SIZE (165), SGI_QUERY_FASTTIMER (166), RTC_MMAP_ADDR (0xaddac000),
`/dev/mmem`, CLOCK_SGI_CYCLE, "The hardware Real-Time-Clock is running too slowly".

The registers themselves are described in chips: the [local block](https://github.com/jamesbraid/chips/blob/main/devices/bedrock_lb/README.md#real-time-clock)
(the period) and the [processor interface](https://github.com/jamesbraid/chips/blob/main/devices/bedrock_pi/README.md#real-time-clock-and-profiling)
(the counter, compares and pending bits).

## Registers the kernel uses

| Uncached address | Register | Kernel use |
|---|---|---|
| 0x9200000001604200 | local block RT_LOCAL_CTRL, bits 13:4 (F) | read only |
| 0x9200000001030100 | processor interface RT_COUNT, 64-bit | read; mapped into user space |
| node window +0x108, +0x110 (and +0x200000 for the second interface) | RT compare A and B | absolute timeout values |
| node window +0x140 to +0x158 (and +0x200000) | RT and profiling enables | set by `hub_rtc_init` |

Established for the addresses and accesses; the register names are chips'.

## The tick period

Established.

- `rtc_resolution` (0xc0000000000680e8, 36 bytes) loads the doubleword at 0x9200000001604200, takes bits 13:4 as F and returns
  `10 * (F + 1)`, the tick period in nanoseconds. That is `2F + 2` periods of a 5 ns clock, so the kernel assumes a 200 MHz input.
  The kernel image has no direct call to it; it is a global symbol.
- The same calculation is inlined everywhere else. 45 loads of the register sit in 36 functions, among them `startrtclock`,
  `timestamp_init`, `init_timebase`, `us_delay`, `nanotime`, `counter_intr`, `startkgclock`, `prof_intr` and
  `query_fasttimer`. The tick rate is `1,000,000,000 / period` hertz, an integer division. A scan of those sites found no store
  through the pointer: the kernel never sets the period.
- `timestamp_init` (0xc00000000006ad88, called from `mlsetup`) stores `timer_freq` (the rate), `timer_unit` (`10^9 / timer_freq`,
  nanoseconds), `timer_high_unit` (the rate again) and `timer_maxsec` (`0xffffffff / rate`).
- At F = 79 the period is 800 ns, the rate 1,250,000 Hz and `timer_unit` 800.

## Who sets F

The boot PROM and then the IO PROM, never the kernel.

- The IP35 PROM writes `F = (hub clock / RTC rate) / 2 - 1` from two flash configuration words. Both shipped payloads hold 200,000,000 and
  1,250,000, so F = 79 ([chips, PROM poll timing](https://github.com/jamesbraid/chips/blob/main/software/firmware/ip35/ip35-prom-poll-timing.md)).
  Its conversion `ticks * (2F + 2) / 200` microseconds matches the kernel's arithmetic. Established.
- The 6.210 IO PROM's global-clock set-up (`io7prom.bin`, 0xc0000000130e3598) computes F the same way, then reads one byte at offset 0x3883
  of a byte array it keeps a pointer to (call at 0xc0000000130e35b8, reader at 0xc0000000130db5bc) and uses that value instead when it is 3 to
  127. Established. That the array is NVRAM is inferred. It writes F to every node with use-internal clear (0x4f0 for 79) and then sets
  use-internal and global-clock enable on the launching node only (0x1000004f1), so only that node drives the clock
  ([chips](https://github.com/jamesbraid/chips/blob/main/devices/bedrock_lb/README.md#further-node-number-scratch-and-clock-observations)).
  Established.
- The PROM's register table gives the local control a default of 0x100000640, F = 100
  ([chips](https://github.com/jamesbraid/chips/blob/main/devices/bedrock_lb/README.md#real-time-clock)). The chip's own power-on value is unknown; no software
  reads the register before the PROM writes it.
- That the hardware really divides a 200 MHz clock as the field name and both readers assume is inferred.

## What the kernel does with the rate

Established.

- `startrtclock` (0xc0000000000677b0, 152 bytes) measures the CPU's Count rate first: the routine at 0xc0000000000698bc raises the
  interrupt level, zeroes CP0 Count, spins until the RTC has advanced by one second of ticks and reads Count (cached after the first call).
  Count ticks per 10 ms go to the per-CPU scheduler interval. So the RTC rate sets the CPU frequency IRIX believes;
  `findcpufreq` returns the measured count rounded to millions.
- It then stores `10 * rate` (10 s of ticks) in `counter_intr_warn_cycles` (0xc00000000163b8c8) and calls `setrtvector`
  (0xc000000000060738), which connects `counter_intr` to interrupt level 7, the CP0 Count/Compare interrupt. The scheduler tick
  runs from Count, not from the RTC; `counter_intr` reads the RTC to notice a late tick. A nonzero tunable below 256 replaces
  the 10 s threshold with that many half-seconds.
- `init_timebase` (0xc0000000000679e4) spins until the counter has advanced 2 s, then warns "System time-of-day chip is not
  advancing" if the TOD chip did not move. A counter that does not count hangs boot here. If the period exceeds 1000 ns (F of 100 or
  more) it raises an alert: "The hardware Real-Time-Clock is running too slowly. Please reset to 1250."
- `us_delay` spins for `usecs * rate / 1,000,000` ticks, truncated.
- The profiling clock runs every `rate / 1000` ticks (1 ms), via `startkgclock` and `prof_intr`.

## The cycle counter in user space

Established unless marked.

- `syssgi(SGI_QUERY_CYCLECNTR, &cycleval)` calls `query_cyclecntr` (0xc000000000067c24, 36 bytes). It stores `timer_unit * 1000`
  (picoseconds per count, 800000 at F = 79; a 32-bit word) through the pointer and returns 0x9200000001030100. The syscall returns the
  cookie 0xaddac000 ORed with the address's low 14 bits, 0xaddac100 ([selectors](syssgi.md)).
- `SGI_CYCLECNTR_SIZE` returns 64 (`query_cyclecntr_size`, 0xc000000000067c6c). `SGI_QUERY_FASTTIMER` returns the period in
  nanoseconds (`query_fasttimer`, 0xc000000000067c48).
- A program opens `/dev/mmem`, maps at the cookie rounded down to a page and adds the remainder back; the public `rtmond` does
  this. `mmmap` (0xc0000000000e75f0) accepts any offset whose low 32 bits are 0xaddac000, maps the page holding
  `query_cyclecntr`'s address, and refuses a writable mapping with EPERM.
- The address is the local-window form, so each processor reads its own node's counter; the counters agree because one node drives
  the global clock (inferred).

## Real-time interrupt set-up

- `hub_rtc_init` (0xc00000000006a03c, 200 bytes, called by `per_hub_init`) returns at once unless the node is the caller's own.
  Otherwise, for **both** processor interfaces (+0 and +0x200000) it stores 1 to the two RT enables (+0x140, +0x148) and 0 to
  the two profiling enables (+0x150, +0x158). Established.
- `set_timer_intr` (0xc000000000068164) stores an absolute counter value in compare A or B of the target processor: bit 0 of the
  processor's per-CPU byte at +1320 picks A or B and bit 1 the second interface (that this byte is the slice number is inferred).
  It then re-reads the counter and handles a target already reached (own processor) or within 2 ticks (another one) in software.
  Established. Pending-bit behaviour and the Cause level are on the
  [processor interface page](https://github.com/jamesbraid/chips/blob/main/devices/bedrock_pi/README.md#real-time-clock-and-profiling).

## Differences between releases

- The public 6.5.7 source fixes 800 ns per tick for SN kernels and does not read F. It maps the counter for user space without
  checking the requested protection. Established (source).
- 6.5.22 `unix.IP35` already reads F (`startrtclock` 0xc000000000067a50, `timestamp_init` 0xc00000000006af78, the same
  arithmetic), has `hub_rtc_init` (0xc00000000006a22c) with the same stores, and refuses a writable mapping. It has no
  `rtc_resolution` symbol. Established.

## Unknown

- What a running Bedrock reads at 0x9200000001604200, and so whether the hardware tick is 800 ns. The code predicts bits 13:4 = 79,
  bit 32 set on the launching node and clear elsewhere, unless the override byte is set. Settled by one 64-bit read per node on a
  running IP35, timed against a known clock.
- The latency of a user-level load of the counter. Settled by a user program that maps it and times about 10^6 reads against
  the counter itself (800 ns tick).

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Registers the kernel uses](#registers-the-kernel-uses) |
| reset values | [Who sets F](#who-sets-f); the chip's power-on value is unknown, would be settled by a Bedrock specification |
| bring-up sequence | [Who sets F](#who-sets-f), [Real-time interrupt set-up](#real-time-interrupt-set-up) |
| interrupts | [Real-time interrupt set-up](#real-time-interrupt-set-up) |
| DMA and descriptor formats | Not applicable: a counter and its control registers |
| byte order | Not applicable: the kernel makes aligned 64-bit loads and stores only |
| error behaviour | [What the kernel does with the rate](#what-the-kernel-does-with-the-rate) (a stopped or slow counter) |
| timing and ordering | [The tick period](#the-tick-period), [Real-time interrupt set-up](#real-time-interrupt-set-up) |
| revision differences | [Differences between releases](#differences-between-releases) |
| software expectations | [What the kernel does with the rate](#what-the-kernel-does-with-the-rate), [The cycle counter in user space](#the-cycle-counter-in-user-space) |
| pixel formats and arithmetic | Not applicable: no pixel data |
| algorithms | [The tick period](#the-tick-period) |
| errata and driver workarounds | [Real-time interrupt set-up](#real-time-interrupt-set-up) (the software check for an already-passed compare) |
| board wiring | Not applicable: the counter and its clock are inside the node controller; the global clock between nodes is on the chips pages |

Checklist: complete

## Cold read

Last read at 15fb1f9a85ac on 2026-12-28: 6 gaps fixed, 2 hardware-only, 3 model approximations listed below.

Read against the QEMU `sgi-origami` model at bd78d032e02e (`sgi-bedrock-lb`, `sgi-bedrock-pi` and the Bedrock manual page). The
hardware-only gaps are the two under [Unknown](#unknown).

- The model resets the local control to the PROM table's 0x100000640 (F = 100), a 1010 ns tick, on which this kernel would raise its
  slow-clock alert if no PROM ran first. The silicon reset value is unknown.
- The model's tick is `10 * (F + 1)` ns on the virtual clock, the reading above, which is inferred for the hardware.
- A counter load costs nothing modelled; the hardware's latency is unknown.

# IRIX 6.5.30 on IP32: how the kernel treats the R10000 family

Question: does the shipped O2 kernel treat an R12000 revision 2.x (270 and 300 MHz parts, 1 MB
secondary cache) differently from a 3.x (400 MHz, 2 MB)?

Answer: **no, except through the secondary-cache size field of Config.** Every CPU-type decision the kernel makes
tests the PRId implementation byte only, and the one place that reads a revision field for an R10000 family part keys
on implementation 0x09 (R10000). The family as a whole is treated very differently from the R5000 and RM7000: the
kernel carries workarounds that run only when the implementation is below 0x23.

Names for this page: R10000, R10K, R12000, R14000, R16000 on O2 and O2+ (IP32), PRId revision, CPU revision check,
Config K0, `set_r10k_config`, `getcachesz`, speculation workaround, `extk0`, `invalidate_range_references`, MFHI
(multiply/divide) workaround, `init_mfhi_war`, bogus instruction bus error, `ibe_isbogus`, `r10k_ecc_errorvec`,
performance counter layout, `r1nk_perf_architecture`, `findcpufreq_raw`, `hinv` CPU line.

The registers themselves are in chips: the
[identity word](https://github.com/jamesbraid/chips/blob/main/devices/r10000_identity/README.md),
[Config and the mode bits](https://github.com/jamesbraid/chips/blob/main/devices/r10000_config/README.md), the
[caches](https://github.com/jamesbraid/chips/blob/main/devices/r10000_cache/README.md) and
[CP0](https://github.com/jamesbraid/chips/blob/main/devices/r10000_cp0/README.md).

## Evidence base

* The 6.5.30 IP32 boot objects, `usr/cpu/sysgen/IP32boot/kernel.o` and the members of `os.a`. `kernel.o 0x...` is a
  section offset in the named object, with names from its symbol table.
* A linked 6.5.30 kernel, the `/unix` of an installed O2 system disk (8410600 bytes, sha256
  `972e86684450941d985ba11b4216013ff7d2e8423128055b96f83c60690d6061`), cited as `unix 0x80...`. It is not in this
  repository's file list.
* The public IRIX 6.5.7 source for names and intent, checked against the binaries. Nothing was run.

The 6.5.22 IP32 objects agree on the points checked: 22 direct PRId reads, the same accesses to the saved PRId word,
the Config write and its table of implementations, the performance-counter layout code, the cache-size routine, the
secondary line mask, the CRIME control mask, the multiply/divide workaround setup and the workaround symbols.
Established. The rest of this page is 6.5.30.

## What reads PRId

* There are 22 `mfc0 ..., PRId` instructions in the whole IP32 boot set, all in `kernel.o`, and 22 in the linked
  kernel. The accessor `get_cpu_irr` (`kernel.o` 0x13610) is the one read that returns the register to callers; the
  others sit in the cache and idle routines (`config_cache` 0x73a4 to 0x7728, `size_2nd_cache` 0x77f4, `_r4600sc_*`
  0x5ba8 to 0x62d0, `wait_for_interrupt` 0x1534, `start` 0x1abc) and each isolates bits 15:8 (`andi 0xff00`) and
  compares them with implementation numbers. Established.
* 241 calls to `get_cpu_irr` were found across `kernel.o`, `os.a` and the other archives, 208 of them in the linked
  kernel. Each either shifts right by 8 within a few instructions (implementation byte; mostly `sra 8` then
  `slti 35`, "implementation below 0x23", which separates R10000 family parts from the R5000 and RM7000) or does not
  use the value as a CPU identity. None extracts the revision nibbles. Inferred: read by pattern, not by tracing every
  value.
* `coproc_find` (`os.a` `machdep.o` 0xb8) saves PRId in a fixed low-memory word. It is read back in exactly these
  places, in the objects and in the linked kernel: `add_cpuboard` (`kernel.o` 0x81f0, the inventory record `hinv`
  prints), `hwperf_overflowed_intr` (0x1d9fc), `r1nk_perf_start_counters` (0x1f688), `r1nk_perf_architecture`
  (0x1fa34) and `map_prda` (`os.a` `syssgi.o` 0x70), which copies the whole word to offset 0xe10 of a process's PRDA
  page, so user code sees the revision. Established.
* `add_cpuboard` also stores `get_cpu_irr`'s result in the global `cpu_prid`, which nothing in the boot set or the
  linked kernel reads. Established.
* Revision-level compares elsewhere: `handle_ii` (`kernel.o` 0x1fdf0, mask 0xfff0, an R5000 revision test) and the
  `_r4600sc_*` routines (R4600, R4700, R4400). None is reachable on an R12000. Inferred.

## What differs inside the family

All on the implementation byte. Established (binary).

| Decision | R10000 (0x09) | R12000 (0x0e) | R14000, R16000 (0x0f) | Where |
|---|---|---|---|---|
| Config.K0 written | yes | yes | yes | table at `kernel.o` rodata 0xa78 |
| Multiply/divide workaround | on | off | off | `init_mfhi_war`, `os.a` `machdep.o` 0x1ca4 |
| Performance counter layout | by revision, below | 4 | 4 | `r1nk_perf_architecture` |
| Counter overflow handler | `r10k_perf_overflow_intr` | `r12k_perf_overflow_intr` | `r12k_perf_overflow_intr` | `hwperf_overflowed_intr` |
| Measured clock adjusted | yes | yes | yes | `findcpufreq_raw` 0x13cf0 to 0x13d00 |

The one revision-keyed site is `r1nk_perf_architecture` (`kernel.o` 0x1fa34). The major nibble is `PRId >> 4 & 0xf`
(`sltiu ..., 3` at 0x1fa6c):

| Implementation | Revision major | Layout returned |
|---|---|---|
| 0x09 (R10000) | below 3 | 1 |
| 0x09 | 3 or more | 2 |
| 0x0e (R12000) | any | 4 |
| 0x0f (R14000, R16000) | any | 4 |
| other | | error message |

So R12000 2.x and 3.x get the same layout. Established. The R14000 and R16000 column says what the code would do; no
O2 module with one is known.

## Bring-up order

Established (binary; 6.5.7 source for names).

1. `start` (`kernel.o` 0x1a10) clears Cause, EntryHi and Status, writes WatchLo and WatchHi to zero (skipped on the
   R4600, R4700, R5000, RM7000 and RM5271), sets PageMask to 0, Wired to 10 and the Context page-table base.
2. `mlsetup` (`os.a` `startup.o` 0x0) calls `config_cache`, then, if the implementation is below 0x23, stores the
   secondary cache size from `getcachesz` in `boot_sidcache_size` and assumes 64 TLB entries with 54 random ones
   (`startup.o` 0x12c to 0x134).
3. `mlreset` (`kernel.o` 0x8738) writes the CRIME control register, and its flag setup writes Config.

### CP0 and CRIME writes

* **Config.K0 = 5** (cacheable coherent, exclusive on write) for implementations 0x09, 0x0e and 0x0f, keeping the other
  bits: `unix 0x80018d0c` to `0x80018d20`; in the objects, the `get_r10k_config` and `set_r10k_config` calls at
  `kernel.o` 0x840c and 0x841c. K0 is the only Config field the kernel writes for this family. Established.
* **Mapped pages use algorithm 3** (cacheable non-coherent): `pte_cachebits` returns 0x18 (`kernel.o` 0x10df0).
  Established.
* **CRIME control** (`mlreset` 0x877c to 0x87ac): bits 13 and 12 (the processor-bus check controls) and bit 9
  (watchdog) are cleared. For the R5000 and RM7000 the same code sets bits 13 and 12 instead. Bits 7:5, the coherent
  read limit, are kept. Established.
* FrameMask (CP0 21) is not written by any boot object. Established.

## Config and the caches

Established.

* `getcachesz` (`kernel.o` 0x1494) takes Config bits 18:16 (SS) and returns `1 << (SS + 19)`, so 512 KB shifted left by
  SS. An R12000 with 1 MB reads SS = 1, one with 2 MB SS = 2; there is no revision-dependent size path.
* The secondary line size is not read from Config: `config_cache` sets `scache_linemask` to 63 (`kernel.o` 0x75a4)
  and, for implementations 0x09, 0x0e and 0x0f, returns without probing the secondary cache (0x75b0 to 0x75e4). The
  kernel therefore treats lines as 64 bytes whatever Config SB says.
* `config_cache` (`kernel.o` 0x737c) takes the primary sizes from Config bits 31:29 (instruction, `1 << (IC + 12)`,
  0x73e4 to 0x73f8) and 28:26 (data, 0x7410 to 0x7420); both read 3 for 32 KB. The R5000 arm (0x7424) reads other
  bits.
* `mlreset` sets `cachecolormask` to 0 for the family (0x893c to 0x8954), so the kernel does no page coloring.
* The flush routines `__cache_wb_inval`, `__icache_inval`, `__dcache_inval`, `__dcache_wb` and `__dcache_wb_inval`
  issue the R10000 Cache Barrier (`cache 0x14`) against a PDA address.

## DMA on a non-coherent O2

Established for what the code does. Inferred for why: an R10000 can speculatively load or store a cached line while a
device is writing the memory behind it, and nothing on the O2 keeps the cache coherent with that write. The steps
below run only when the implementation is below 0x23, except where noted.

* Only the first 8 MB of memory is used through kseg0 (2048 pages: `setupbadmem`, `kernel.o` 0x8cf4;
  `is_extk0_pfn` 0x92c4). Kernel memory that would have been above it is mapped in kseg2 (`extk0_mem_alloc`, `kernel.o`
  0x950c) through two wired TLB entries, indexes 1 and 2 (`extk0_wiremem` 0x9438). The 8 MB lies inside CRIME's
  coherent read limit at every setting of that field (inferred; the limit starts at 8 MB).
* Before DMA, `invalidate_range_references` (`os.a` `fault.o`) removes TLB references to each page of the buffer and
  then cleans the lines. `__vm_dcache_inval`, `__vm_dcache_wb_inval`, the `dki_dcache_*` entry points, `biophysio`,
  `fast_userdma` and `dsioctl` call it in place of a plain cache operation.
* `bdstrat` checks a read buffer's pages before the driver's strategy routine (`mh_r10000_check_read_bp`, `os.a`
  `pda.o` 0x138c to 0x13b4).
* The ISA DMA ring buffer is allocated uncached, on every processor (6.5.7 source, `isa_dma_buf_init`; not re-read in
  the binary).
* Flushes of pages outside kseg0 go through a dedicated even/odd page pair whose mapping is removed afterwards
  (6.5.7 source; not re-read in the binary).

## Interrupts

Established (binary). The R10000 performance counters share IP7 with the Count/Compare timer: the timer handler
`r4kcount_intr_r4000` (`kernel.o` 0xcee8), for implementations below 0x23, first calls `hwperf_overflowed_intr` and
handles a counter overflow if one is pending, and only otherwise runs the clock tick. `set_hwperf_intr` (`kernel.o`
0x9f78) is present, and nothing in the linked kernel calls or takes its address. Device interrupts come through CRIME and do not depend on
the processor.

## Errata workarounds

Established (binary; the 6.5.7 source states the intent).

* **Multiply/divide, R10000 only.** `intrnorm` (`kernel.o` 0x14abc) checks, on an interrupt, whether the workaround is
  enabled and the interrupted user thread owns the FPU. If so it looks at the instruction before EPC, and for an
  integer multiply or divide (SPECIAL functions 0x18 to 0x1f) runs it again from a per-CPU 128-byte buffer, after a
  data write-back-invalidate and instruction invalidate of that word, then compares LO and repairs HI. `init_mfhi_war`
  builds the buffer on every R10000 family part and disables the workaround unless the implementation is 0x09, at any
  revision.
* **Spurious instruction bus error.** `trap` and `k_trap` call `ibe_isbogus` (`os.a` `trap.o` 0x4498) on an
  instruction bus error. It reads the address again with `badaddr_val` and ignores the exception if the read
  succeeds. No PRId test.
* **Speculation around DMA.** [DMA on a non-coherent O2](#dma-on-a-non-coherent-o2).

Unknown: which R10000 revisions have the multiply/divide fault and its exact trigger; would be settled by the R10000
silicon errata sheets for each revision. The kernel does not depend on the answer.

## Errors and exceptions

Established. For implementations below 0x23, `_hook_exceptions` copies `_r10k_ecc_errorvec` (`kernel.o` 0x1594c to
0x15964) to the uncached cache-error vector at 0xa0000100 (0x152a8 to 0x15310). The handlers behind it are
`r10k_ecc_exception` (0x446c), `r10k_ecc_handler` (0x4b50) and `r10k_ecc_panic` (0x5158); what they read from the
processor was not followed for this page.

## Clock rate and Count

The kernel measures Count against the CRIME timer (`findcpufreq_raw`, `kernel.o` 0x13b78) and snaps the result to the
nearest of 39 values from 66.580 to 250.565 MHz (table at `.data` 0x28e8), keeping the raw value only if it is more
than 4 MHz above the top. Established. For implementations 0x09, 0x0e and 0x0f it then moves 90.000 to 87.641,
100.227 to 97.953 and 150.339 to 150.345 MHz, so an R10000 is not reported at an R5000 speed. `cpu_mhz_rating` rounds
the bands around 97.5, 125 and 150 MHz and doubles, since Count runs at half the pipeline clock: that gives the `hinv`
figures 195, 250 and 300 MHz. Established (6.5.7 source; the implementation tests seen in the binary).

## What a model must provide

Software expectations drawn from the sections above, inferred; nothing here is a hardware measurement.

* A PRId implementation byte of 0x09 or 0x0e. The revision nibbles are printed, copied to the PRDA and, on the R10000
  only, pick the counter layout.
* Config SS matching the fitted secondary cache, IC and DC reading 3, and a writable K0 that accepts 5.
* CACHE operations including Cache Barrier, without exceptions on a mapped PDA address.
* Counter overflow on IP7, and Count at half the processor clock as seen against the CRIME timer.
* Nothing for the speculation or multiply/divide workarounds: they run correctly on a processor that neither
  speculates nor has the fault. The multiply/divide path does need a stored instruction followed by those two CACHE
  operations to be fetchable.

## Not settled

* Unknown: what user programs do with the revision they get from the inventory record or the PRDA. Would be settled
  by reading `hinv` and the libraries.
* Unknown: whether any route reads the saved PRId word through a PDA pointer and offset, not its fixed address. Would
  be settled by a data-flow pass over the linked kernel.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [CP0 and CRIME writes](#cp0-and-crime-writes) |
| reset values | Not applicable: processor reset values are on the chips Config page; the kernel's own initial writes are in [Bring-up order](#bring-up-order) |
| bring-up sequence | [Bring-up order](#bring-up-order) |
| interrupts | [Interrupts](#interrupts) |
| DMA and descriptor formats | [DMA on a non-coherent O2](#dma-on-a-non-coherent-o2) |
| byte order | Not applicable: the processor's byte order is a reset mode bit and the kernel does not choose it |
| error behaviour | [Errors and exceptions](#errors-and-exceptions) |
| timing and ordering | [Clock rate and Count](#clock-rate-and-count) |
| revision differences | [What differs inside the family](#what-differs-inside-the-family) |
| software expectations | [What a model must provide](#what-a-model-must-provide) |
| errata and driver workarounds | [Errata workarounds](#errata-workarounds) |
| board wiring | Not applicable: this page is kernel behaviour; the CRIME control bits it touches are in [CP0 and CRIME writes](#cp0-and-crime-writes) |

Not applicable (algorithms, pixel formats and arithmetic): CPU setup computes nothing device-specific and carries no
pixel data.

Checklist: complete

## Cold read

Last read at a2969b8c830e on 2026-12-28: 5 gaps fixed, 2 hardware-only, 4 model approximations listed below. Read against
QEMU `sgi-origami` at bd78d032e02e. The hardware-only gaps are whether a real O2 raises the spurious instruction bus
error `ibe_isbogus` filters, and the reset mode word a real O2 module drives.

- The model has no speculation and no cache incoherence, so the DMA and multiply/divide workarounds never matter.
- Cache Barrier has no case of its own in the model's CACHE routine and does nothing after address translation.
- Only performance counter event 0, Cycles, counts.
- The O2 reset mode word the model sets is a legal choice, not a measured one.

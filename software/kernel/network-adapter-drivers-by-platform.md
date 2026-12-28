# Which NIC drivers each IRIX 6.5 kernel class links: `tg`, `eg` and `xg` (Xframe) on Origin 200 / Origin 3000 / Octane

Names for this page: `tg`, `if_tg`, Tigon3, BCM5701, SGI PCI cards 9210283 (copper) and 9210284 (fibre); `eg`,
`if_eg`, Tigon2, Alteon AceNIC, IRIS Gigabit Ethernet, `egconfig`, PCI 0x10a9:0x0009; `xg`, `if_xg`, `if_xframe`,
`xframe`, Neterion, S2io, Xframe, SGI 10-Gigabit Ethernet Network Adapter, card 030-2010-001, PCI 0x17d5:0x5831
and 0x5731, subsystem 0x10a9:0x8020, `xgcmd`. Releases are IRIX 6.5.30 and 6.5.22. The O2 (IP32) and Indy (IP22)
kernels of those releases link none of the three.

What each controller does on the bus is in the chips repository:
[Tigon](https://github.com/jamesbraid/chips/blob/main/devices/tigon/README.md) (`eg`),
[BCM5701](https://github.com/jamesbraid/chips/blob/main/devices/bcm5701/README.md) (`tg`) and
[Xframe](https://github.com/jamesbraid/chips/blob/main/devices/xframe/README.md) (`xg`). The `tg` driver itself is read
in [the IP27 tg page](ip27-tg-driver.md) and [the IP35 tg page](ip35-tg-driver.md).

## Presence by kernel class

| driver | IP27 (Origin 200, 2000) | IP30 (Octane) | IP35 (Origin 300, 3000, Fuel) | IP32 (O2) | IP22 (Indy) |
|---|---|---|---|---|---|
| `if_tg` | yes | yes | yes | no | no |
| `if_eg` | yes | yes | yes | no | no |
| `if_xg` | no | no | 6.5.30 only | no | no |

Established, from the boot object directories `usr/cpu/sysgen/IPnnboot` of both releases and, for IP27, IP30 and IP35,
the symbol tables of the linked kernels: `if_tginit` and `if_eginit` are in all three, and `if_xframeinit`,
`if_xframeattach` and `xframe_devids` are in the 6.5.30 `unix.IP35` alone (the `xframe` in the other kernels' tables is
the unrelated `llc2_rxframe`). No linked IP32 kernel is held.

The generic system file `var/sysgen/system/irix.sm` says `USE:` for all three drivers, the IP35 variant does the same,
the IP30 variant names `if_eg` and `if_tg` only and the IP32 variant names none (6.5.30, established). `system(4)` makes
`USE:` behave as `EXCLUDE` when the object is not in `/var/sysgen/boot`, so an Origin 200 kernel drops `xg` at link
time, not at probe time. That IP27 takes the generic file is inferred from there being no IP27 variant.

IP22 has an object called `if_eg2.o` (6.5 base and 6.5.22) which is not the Tigon driver: its `master.d` entry calls it
a shell for the GIO `if_ec2` Ethernet driver on Indy expansion slots. Established. The 6.5 base `IP32boot` also holds
an `if_eg2.o`; the 6.5.22 and 6.5.30 ones do not.

## What each driver matches

| driver | vendor:device | subsystem | `master.d` flags, prefix, dependency (6.5.30) |
|---|---|---|---|
| `if_tg` | 0x14e4 with 0x1645, 0x1648 or 0x16a8 | 0x10a9 with 0x8010 to 0x8014, required | `cs`, `if_tg`, `bsd` |
| `if_eg` | 0x10a9:0x0009 | not registered | `cs`, `if_eg`, `bsd` |
| `if_xg` | 0x17d5:0x5731 or 0x5831 | in the table, not compared | `cs`, `if_xframe`, `bsd` |

Established. The `tg` rows are in [the IP35 tg page](ip35-tg-driver.md#which-controllers-it-accepts).

## `xg` (Xframe 10 Gigabit, 6.5.30 IP35 only)

- Established: the match table `xframe_devids` has two rows of 0x80 bytes, 0x17d5:0x5731 and 0x17d5:0x5831, each with
  subsystem 0x10a9:0x8020. The match routine (`xframe_pci_cfg_rd_all`) compares only vendor and device. No match
  returns EINVAL. On a match it sets bits 0x140 (SERR and parity error enable) in the command register.
- Established: SGI's card reports the single-function ID. The 6.5.30 `xgcmd(1M)` page shows `xgcmd inventory` printing
  "SGI Xframe Fiber" as 0x17d5:0x5831, subsystem 0x10a9:0x8020, board revision 0. 0x5731 is the alternate form of the
  same Xframe I in Linux's `s2io` driver (inferred). The Xframe II IDs, 0x5832 and 0x5732, are not in the table.
- Established: `xg(7M)` lists one supported device, part 030-2010-001, a PCI-X card with an Xframe MAC and fibre media.
- Established: `if_xframeinit` registers each distinct vendor/device pair with the PCI layer under the driver prefix
  `if_xframe`. `if_xframeattach` allocates 0x1780 bytes of state, maps BAR window 0 (space 8, 0x3130 bytes) and window
  2 (space 10, 0x100000 bytes), allocates a 64-bit DMA map with flags 0x1061, names the interface `xg%d` and announces
  "10 Gigabit Ethernet: xg%d, module %s, %s %s bus %d slot %d". PCI-X speed strings ("66 MHz", "133 MHz") are reporting
  and tuning only, not gating.
- Established: tunables are not in `master.d`. The network start script runs
  `xgcmd set_configs xgN /etc/config/xgcmd.options` before `ifconfig` for each `xg*` interface. The shipped file sets
  `tx_fifo_len` 512, `tx_fifo_num` 1, `txd_per_list` 8, `rx_ring_num` 1, `rx_block_num` 8, `ignore_linkdown` 0,
  `tx_urange_a`/`b`/`c` 8, 12, 16, `max_tx_pkts_indicated` and `max_rx_pkts_indicated` 256, `mac_mask` and `mac_addr`
  0, `accept_bcast` 1, `hw_cksum_rx` and `hw_cksum_tx` 1, `intr_cpu` -1, `sendQ_size` 512, `flow_ctrl` 3, `l2ipfrag` 0
  and `l2tcpseg` 1.
- Established: the attach path has no platform check, and every external symbol `if_xg.o` references is defined in the
  6.5.30 `unix.IP27` and `unix.IP30` as well as in `unix.IP35`. Unknown: whether it would attach and pass traffic there.
  A boot of an IP27 kernel relinked with the object would show whether the software runs; a real Origin 200 is needed
  for the hardware, which SGI's adapter guide (007-4669-003) does not list as supported.

## `eg` (Tigon2, SGI device 0x10a9:0x0009)

- Established: `if_eginit` registers vendor 0x10a9 (SGI) device 9 under `if_eg`. The driver needs firmware downloaded
  by userland: `egconfig` carries a Tigon2 image and loads it through an ioctl on the interface. Until then `eg_init`
  fails with "eg%d: No Firmware found" and `ifconfig` is refused ("Please run egconfig eg%d before running ifconfig for
  this interface"). The network start script runs `egconfig` with `/etc/config/egN.options` before `ifconfig` for every
  `eg*` interface and prints "Downloading firmware for <interface>". There is no separate firmware file.
- Established: the driver requires firmware major release 12 ("egconfig driver mismatch, driver needs rev 12, egconfig
  is rev %d", 6.5.30 `if_eg.o`). The `egconfig` of both 6.5.22 and 6.5.30 carries release 12.4.10, text at 0x4000,
  length 0x11b70. The 6.5.7 source carries the older 12.4.3, length 0x117c0.
- Established: the 6.5.30 `egconfig` takes `-l [0|1]` (link negotiation), `-f [0|1]` (flow control) and `-q` (query).
  The 6.5.7 program instead took `-l` and `-r n` (receive request buffers, 2 to 6). In 6.5.30 that count is the
  `request_rrbs` array in `master.d/if_eg` (0, or 2 to 8; default 0).
- Established: the rest of `master.d/if_eg` (6.5.30) sets MTU 1500, send coalescing 64 descriptors or 4608 us, receive
  coalescing 130 descriptors or 900 us, hardware TCP/UDP checksums both ways (`eg_chksum` 3) and link preference 0.

## `tg` (Tigon3, BCM570x)

- Established: no firmware download and no setup is needed to bring the interface up. `tg(7M)` names the BCM5701 cards
  9210283 (copper) and 9210284 (fibre). Settings are in `/etc/config/tgconfig.options`; the start script runs
  `tgconfig -s` when that file is non-empty and `/hw/net/if_tg` exists. Details are in
  [the IP27 tg page](ip27-tg-driver.md#which-controllers-it-takes).

## Behaviour checklist

This page covers which kernels carry which driver. Controller behaviour belongs to the chips pages linked at the top.

| Section | Answer |
|---|---|
| register map | Not applicable: on the chips pages |
| reset values | Not applicable: on the chips pages |
| bring-up sequence | [`eg` firmware download](#eg-tigon2-sgi-device-0x10a90x0009); `xg` and `tg` settings are under their own headings |
| interrupts | Not applicable: on the chips pages |
| DMA and descriptor formats | Not applicable: on the chips pages |
| byte order | Not applicable: on the chips pages |
| error behaviour | [What `eg` does without firmware](#eg-tigon2-sgi-device-0x10a90x0009) |
| timing and ordering | [`xgcmd` runs before `ifconfig`](#xg-xframe-10-gigabit-6530-ip35-only), as does [`egconfig`](#eg-tigon2-sgi-device-0x10a90x0009) |
| revision differences | [Presence by kernel class](#presence-by-kernel-class) |
| software expectations | [What each driver matches](#what-each-driver-matches) |
| pixel formats and arithmetic | Not applicable: network controllers |
| algorithms | Not applicable: on the chips pages |
| errata and driver workarounds | Not applicable: on the chips pages |
| board wiring | Not applicable: add-in cards |

Checklist: complete

## Cold read

Last read at 07755f3 on 2026-12-28: 6 gaps fixed, 2 hardware-only, 1 model approximations listed below.

- QEMU's `xframe` defaults the subsystem IDs to 0; SGI's card reports 0x10a9:0x8020. IRIX attaches either way, but
  `xgcmd inventory` would show the difference. Set `subsystem-vendor-id` and `subsystem-id` to match the card.

Hardware-only: whether `xg` works in an Origin 200; the subsystem IDs and revision an IRIS Gigabit Ethernet (`eg`)
card reports.

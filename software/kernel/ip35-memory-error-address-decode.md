# IP35 kernel: the readers of the memory-controller configuration word

The IRIX 6.5.30 IP35 kernel (`6.5.30/unix.IP35`, a linked 64-bit image with a symbol table) sizes memory from the node
board's KLCONFIG memory component, not from a hub register ([klconfig.md](../../formats/klconfig/README.md), "Memory sizing"). It
does read the Bedrock memory controller's configuration word, in two places: the routines that turn a memory error's
address into a DIMM name, and the two page accessibility checks. Also asked for as: `MD_MEMORY_CONFIG`, the Bedrock or
SN1 memory/directory configuration register, bank select or bank swap, cell protection enable, `mdir_xlate_addr_mem`,
`memory_read_accessible`, DIMM decode for Origin 3000, Onyx 3000, Origin 300, Origin 350, Fuel and Tezro memory errors.

Labels are established, inferred and unknown. Method: Capstone disassembly of the linked image (`retools/tools/hostfacts.py`).
The word's layout is on [the Bedrock memory/directory page](https://github.com/jamesbraid/chips/blob/main/devices/bedrock_md/registers.md#register-memory_config).

## What is read

The word is at register offset +0x780008. Two literal-pool slots reach it: the local form `0x9200000001780008`
(`gp` + 2952) and the node-alias base `0x9200000001f80000` (`gp` + 2392), with the word at +8. `gp` is
0xc000000001643770. **Established:**

- The local-form slot is loaded only by the three decode routines below.
- The node-alias base is loaded by `memory_read_accessible`, `memory_write_accessible`, `fetchop_flush` (which reads
  +0x20 and +0x28), `hub_error_clear` (+0x58) and `log_md_errors` (+0x40 and +0x58). Only the first two read +8.
- A third slot, the local base `0x9200000001780000` (`gp` + 2752), is loaded once, by an unnamed routine at
  0xc00000000005bee0 that reads offset 0.
- No store to the word goes through these slots, and a search for `lui` forms of the offset finds none either
  (`save_hub_md_error` builds 0x780000 and reads +0x40 and +0x48).

## Bits the kernel uses

| Bits | Meaning | Reader |
|---|---|---|
| 33:32 | bank select S: software bank = lane-order bank XOR S | the three decode routines |
| 44 | cell protection enable (name from the public Linux 2.5.40 SN1 header) | the two accessibility checks |

## The two accessibility checks

`memory_read_accessible` (0xc00000000004f58c) and `memory_write_accessible` (0xc00000000004f760) take a physical
address and return 1 or 0. **Established** (both read in full):

1. The node is address bits 39:33. When `memory_iscalias` is true it is the local node (`get_nasid`) instead, and the
   address becomes that node's address with bits 32:0 kept.
2. The region is `get_region` of the calling processor's node (0xc00000000004ed04): a halfword from a per-node table,
   halved when a kernel flag is zero. That the table maps compact node numbers to NASIDs is **inferred** from the
   argument.
3. If bit 44 of the node's configuration word is set and the region's bit is set in the current-cell vector (node
   alias + 0), the answer is 1.
4. Otherwise the routine reads the node's directory configuration register (node alias
   `0x9200000001fc0000`) for its premium bit 0, then one protection entry at
   `0x90000001c0000408 | node << 33 | ((addr >> 3) & 0x3ffff800) | ((region & 0x1e) << 5) | ((addr >> 3) & 0x30)`.
5. The region's byte in the entry is at bit 16 × (region & 1) for standard directory, and at bit
   32 × (region & 1) + 16 × ((region >> 5) & 1) for premium.
6. A read is allowed for byte 0xff or 0x0f, a write only for 0xff. That 0x0f means read-only is **inferred** from this.

Callers: `page_read_accessible`, `page_write_accessible`, `error_check_memory_access` and an unnamed routine after
`dump_hub_registers` (calls at 0xc0000000002c9c00 and 0xc0000000002c9df4). **Established.**

## The three decode routines

Each takes a text buffer, an address and (except `sdir`) a failing bit number. Each loads the word, takes S from bits
33:32 and forms A = (address & 0x1ffffffff) XOR (S << 30). The strings are `DIMM%lld` and `DIMM%lld and/or DIMM%lld`
(0xc000000001525778, 0xc000000001525758). **Established** for all arithmetic (all three read in full).

- `mdir_xlate_addr_mem` (0xc00000000006b9ec, data memory): the pair is bits 32:31 of A. The third argument is the
  failing bit number from `mdir_xlate_syndrome` (check bits 0 to 7, data bits 8 to 71), or negative when no single bit
  is known, which names both DIMM 2 × pair and 2 × pair + 1. Otherwise the DIMM is 2 × pair plus bit k of a constant,
  k = bit / 8. The constant is 0x1aa when address bit 3 is set and 0x1e when it is clear.
- `mdir_xlate_addr_pdir` (0xc00000000006ba90, premium directory): DIMM 2 × pair plus one when bit 4 of the third
  argument is set; a negative argument names both.
- `mdir_xlate_addr_sdir` (0xc00000000006bb10, standard directory): DIMM number = bits 32:30 of A.

`memerror_sbe_intr` passes `mdir_xlate_addr_mem` the address from the memory error register (bits 32:3) and the
syndrome's bit number, and calls `pdir` or `sdir` through pointers at `gp` - 22232 and - 22224. An unnamed caller at
0xc00000000007badc passes -1. **Established.**

So the address in the memory error register is the software-view address, and S turns it back into the lane-order bank
the DIMMs sit in. **Inferred** from the XOR: that is the only reading under which the printed DIMM is the failing one.

## Bank select and memory sizing

The kernel's IP35 slot-size routine `slot_psize_compute` (0xc00000000004f408) XORs the slot number with the halfword at
+58 of the memory component ([klconfig.md](../../formats/klconfig/README.md)). That halfword is S: the IP35 PROM's KLCONFIG builder
stores bits 33:32 of the word there (`ip35prom` 6.210 at 0x1fc54788) and records the bank sizes in the word's lane
order (chips repository, `platforms/ip35/memory-population.md`). **Established** for both sides.

- S permutes address bits 31:30 only, so a node's eight 1 GB slots move within each group of four that share bit 32.
- A node whose bank 0 is empty sizes and addresses memory correctly; a reader that puts entry i of the size array at
  i GB without the XOR does not.
- Software that never reads S sees its effect only in the error decode, provided the access path applies the XOR.

## The 6.5.22 build

In `6.5.22/unix.IP35` the two checks are at 0xc00000000004fe84 and 0xc000000000050058, `get_region` at
0xc00000000004f5fc and the decode routines at 0xc00000000006bbdc, 0xc00000000006bc80 and 0xc00000000006bd00. They
match 6.5.30 instruction for instruction apart from jump targets and `gp` displacements. **Established.**

## Unknown

- The power-on value of bit 44. No kernel store to the word was found, and the PROM's stores listed in the chips
  repository's `software/firmware/ip35/prom-md-config.md` keep the upper half or set only bits 56 and up, so the
  kernel sees whatever reset left. Hardware-only: a read before the PROM runs, or a Bedrock reset specification.
- Which physical socket each DIMM number is. No kernel table says. A C-brick or Origin 350 service figure labelling
  the sockets, or a board with one known bad DIMM, would settle it.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [What is read](#what-is-read) and [Bits the kernel uses](#bits-the-kernel-uses) |
| reset values | [Unknown](#unknown) |
| bring-up sequence | Not applicable: the kernel only reads the word; the PROM programs it (chips repository, `software/firmware/ip35/prom-md-config.md`) |
| interrupts | [The decode runs from the memory error handler](#the-three-decode-routines) |
| DMA and descriptor formats | Not applicable: register and backdoor loads only |
| byte order | Not applicable: whole 64-bit loads on a big-endian machine |
| error behaviour | [The three decode routines](#the-three-decode-routines) |
| timing and ordering | Not applicable: none of these routines polls or waits |
| revision differences | [The 6.5.22 build](#the-6522-build) |
| software expectations | [The two accessibility checks](#the-two-accessibility-checks) and [Bank select and memory sizing](#bank-select-and-memory-sizing) |
| pixel formats and arithmetic | Not applicable: no pixel data |
| algorithms | [Protection entry address](#the-two-accessibility-checks) and [DIMM decode](#the-three-decode-routines) |
| errata and driver workarounds | Not applicable: no workaround code in these routines |
| board wiring | [Unknown](#unknown) |

Checklist: complete

## Cold read

Last read at ec8871b on 2026-12-28: 6 gaps fixed, 2 hardware-only, 1 model approximation listed below. Model source read:
`hw/misc/sgi-bedrock-md.c` on `sgi-origami` at `bd78d032e02e`.

The hardware-only items are the two under [Unknown](#unknown). The model already keeps bits 33:32 and 44, resets the
current-cell vector to all ones, applies S on the access path and latches the software-view address and syndrome.

- The model treats an access as a protection entry only when address bits 9:6 are zero, so for a region of 2 or more
  the address in step 4 reads a directory word instead, and the accessibility answer can be wrong.

# IP35 kernel: the graphics board EEPROM label path (6.5.30)

How the Odyssey (VPro V10 and V12) driver on an IP35 host gets the graphics board's `_nic` label from an EEPROM read through the system controller (the L1): which machines take this path, what is asked for, how the reply must look, and what the kernel makes of the bytes. The other path, a one-wire part read at `board + 0x10dc`, is in [the chips NIC page](https://github.com/jamesbraid/chips/blob/main/questions/v12-nic.md).

Also asked for as: `odsy_set_gfx_mfg_nic_name fail: NULL nic_info`, `odsy_attach: odsy_set_gfx_mfg_nic_name failed`, `_nic`, `nic_info`, V12 EEPROM, graphics board FRU record, `eeprom_vertex_info_set`, `gbrick_eeprom_read`, `read_board_ia`, L1 request `0x0006`, EEPROM component 2 or 3, `ODY128VERSIONB`, `ODY128B1_2`, `ASTODY`, the `hinv` graphics `Name:` field.

Labels are as in [AGENTS.md](../../AGENTS.md). The binaries are `6.5.30/unix.IP35` (addresses `0xc0000000000...`, written short below) and `IP35boot/odyssey.a(odsy_init.o)`. L1 firmware facts are from the `l1.bin` of IRIX 6.5.30 (L1 1.44.0). Nothing here is hardware evidence for what a real board holds.

## Which machines read the EEPROM

`odsy_attach` (`odsy_init.o` `0x8b4` to `0x970`) reads the label only when bits 31:28 of the board's word at `+4` are at least 2. It then picks a path (**established**):

- If bits 15:12 of the host's class word for the node are 4, or `get_chimera_type(nasid)` is nonzero, it calls `eeprom_vertex_info_set(0x800, nasid, vertex, 0, 0)`.
- Otherwise it calls `nic_vertex_info_set` on `board + 0x10dc`.

`nasid` is the node that masters the graphics widget. `get_chimera_type` (`0x4167c`) returns a value cached by `set_sn12_type` (`0x41550`). For class 4, 8 or `0xc` it asks nothing and leaves 0. Otherwise it asks the L1 for the brick-type character (request `0x0003`) and maps it (**established**):

| Brick type | L1 name | Chimera type |
|---|---|---:|
| `7` (`0x37`) | Chimera Server | 1 |
| `8` (`0x38`) | Chimera Blade | 2 |
| `9` (`0x39`) | Chimera WS | 3 |
| `0` (`0x30`) | CGN Voyager | 4 |
| `Q` (`0x51`) | Rackmount WS | 5 |
| any other | | 0 |

So a Fuel (class 4, from [the node class page](ip35-node-class-and-link-checks.md)), an Onyx 350 and a Tezro use the EEPROM, and an Origin 300-class board (class 8) uses the one-wire part (**inferred** from the class and L1 names). Which character a physical Tezro's L1 reports is unknown, settled by its reply to request `0x0003`; `9` and `Q` both lead here ([Tezro L1 identity](https://github.com/jamesbraid/sysco/blob/main/platforms/bricks/tezro-l1-brick-identity.md)).

## The read

`eeprom_vertex_info_set` (`0x91fac`) returns at once if the vertex already has `_nic`. Otherwise it allocates 2048 bytes and calls `eeprom_str`, which for flag `0x800` uses `gbrick_eeprom_read` (`0x93cc8`). That opens a channel to the L1 of the graphics widget's master node (the local one through `get_elsc`) and calls `read_board_ia(sc, fd, component, out)` (`0x931ec`). **Established.**

The component is a constant, not derived from the widget or slot (`0x93d64` to `0x93ddc`, **established**):

| Host | Component | L1 record |
|---|---:|---|
| class 4 (Fuel) | 3 | `XIO` |
| Chimera type nonzero | 2 | `ODYSSEY` |

The record names come from the L1 images. The Fuel image registers eight records (table at `0xffe49a38`, count 8 at `0xffe4975a`): `NODE`, `MAC`, `PIMM`, `XIO`, then four DIMMs, the same in the `l1.bin` of every release from 6.5.22 to 6.5.30. The type `7` and type `9` tables of the 1.44.0 MIPS image both have `ODYSSEY` at index 2, and its component hook passes 2 through unchanged for those types and `Q` ([sysco record tables](https://github.com/jamesbraid/sysco/blob/main/software/firmware/l1/ip53-eeprom-record-tables-1.44.0.md)). `Q` uses the type `7` list, and a blade is identified by the same interface-board record as a server, so it gets that list too (**inferred**). That a record's index is its component number once registered is **inferred**. No identification record yields type `0`; it can only come from a stored setting.

A host that is neither class 4 nor Chimera never reaches this reader; its branch here would pass an uninitialised word as the component.

## Request and reply

`read_ia` (`0x929b8`) sends request `0x0006` with four integers: component, area 2 (the board information area), offset and length. After the four-byte address word come the 16-bit code, an argument count of 4, then for each argument a type byte 0 and a big-endian 32-bit value, so component is at byte 8, area at 13, offset at 18 and length at 23. **Established** (`sc_construct_msg`, `0xd4b84`).

The reply `sc_interpret_resp` (`0xd4e0c`) accepts is a 32-bit status, an argument count of 2, an integer (type byte 0) giving **the bytes remaining after this chunk**, then a binary field: a byte `0x80 | n` and `n` data bytes. Any other shape is an error. **Established.**

The first request asks for 64 bytes at offset 0. The offset then rises by 64 and the length is the smaller of 64 and the remaining count. The loop ends when the remaining count is 0, not on a short chunk. One request is outstanding at a time. **Established.**

The data goes into a 512-byte buffer on the kernel stack and nothing checks the bound, so a model must not report an area longer than that. **Established.**

## When the read fails

**Established** (`0x92a6c`, `0x916f0`, `0x92058` to `0x920a0`):

- A transport error, a negative status or a malformed reply makes `read_ia` return 1.
- `read_board_ia` also fails if byte 1 of the area (its length) is 0, or with 3 if the checksum is wrong.
- The formatter fails, and `eeprom_str` returns 4, if the type byte of the part, product name, serial or revision field does not have both top bits set.

In every case the 2 KB buffer is freed and **no `_nic` label is added**: there is no "not present" text, unlike the one-wire path. `odsy_set_gfx_mfg_nic_name` then finds no label, logs the `NULL nic_info` alert, and attach carries on. In the Origin 300 image the L1 answers `-104` for an EEPROM it could not probe and `-107` for a bad area checksum ([sysco board records](https://github.com/jamesbraid/sysco/blob/main/software/firmware/l1/board-records.md)); that the tower and 2U images do the same is **inferred**.

## The board area

The layout is the board information area of the public IPMI Platform Management FRU Information Storage Definition, with SGI fields after the part number. The kernel reads it in this order (`eeprom_decode_ipmi_fields` `0x92d54`, `eeprom_decode_sgi_fields` `0x92e44`, **established**):

| Field | Size | Longest data that fits | In the label |
|---|---|---:|---|
| format version | 1 | | no |
| area length, in 8-byte units | 1 | 64 units (512 bytes) | no |
| language | 1 | | no |
| manufacture date | 3 | | no |
| manufacturer | type/length, data | 10 | no |
| product name | type/length, data | 14 | `Name` |
| serial number | type/length, data | 10 | `Serial`, `Laser` |
| part number | type/length, data | 20 | `Part` |
| FRU file ID slot | exactly one byte, skipped | | no |
| SGI field 1 | type/length, data | 2 | `Revision` |
| two bytes | raw | | no |
| SGI field 3 | type/length, data | | no |
| further fields | see below | | no |
| checksum | last byte of the area | | no |

A type/length byte is the type in bits 7:6 (`11` is ASCII) and the length in bits 5:0. A longer data field runs into the next one in the decoder's scratch record and garbles the label.

For versions 0 and 1, `0xC1` after SGI field 3 ends the fields; anything else makes the kernel decode further encryption fields and then, unless `0xC1` follows them, network fields. For version 2 and up, the first data byte of the next field selects them: 0 encryption, 1 encryption and network, 2 none, 3 configuration. None of these reach the graphics label.

All `length * 8` bytes of the area, the checksum byte included, must sum to 0 modulo 256.

## The label

The formatter at `0x90af4` (the symbol table calls it `fawlty_disk+0x90`, which is wrong) builds (**established**):

```
Part:<part>;Name:<name>;Serial:<serial>;Revision:<rev>;Group:ff;Capability:ffffffff;Variety:ff;Laser:<hex>;
```

The group, capability and variety are constant text. `Laser` is 16 hex digits made from the serial: a 64-bit value that takes each letter or digit in turn as `value * 36 + digit`, skipping other characters, and replaced by a time-based value if the result is 0 (`generate_unique_id`, `0x9143c`).

`copy_ascii_field` (`0x912cc`) turns `:` and `;` into `?`, byte `0xff` into a space, and other bytes below `0x20` or above `0x7e` into `.`. In the part, serial and revision, `_` also becomes `-`; in the name it stays. So `ODY128VERSIONB` and `030-1611-001` pass unchanged.

`odsy_set_gfx_mfg_nic_name` (`odsy_init.o` `0x5c4`) copies the token after `Name` into the board record at `+0xb4d0`. What the driver does with the name is in [the chips NIC page](https://github.com/jamesbraid/chips/blob/main/questions/v12-nic.md).

## What a model must do

Answer request `0x0006` for component 2 (Chimera hosts) or 3 (Fuel), area 2, with a board area that has a nonzero length, a correct checksum and ASCII type bytes on the four label fields. Version 0 with `0xC1` after SGI field 3 is enough. Components 0 and 1 are other boards and do not supply this label. A model that refuses the graphics component boots with the alert and no graphics `_nic`, which is what IRIX would do on a machine whose L1 could not read the board.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | Not applicable: this path reads no board register beyond the gate word in [Which machines read the EEPROM](#which-machines-read-the-eeprom) |
| reset values | Unknown: the contents of a real board's EEPROM; settled by an L1 `eeprom` or `serial all` listing, or a component read, from a machine with the board |
| bring-up sequence | [Which machines read the EEPROM](#which-machines-read-the-eeprom) and [The read](#the-read) |
| interrupts | Not applicable: the reply comes back over the system controller link, not from the graphics board |
| DMA and descriptor formats | Not applicable: no DMA; message formats are in [Request and reply](#request-and-reply) |
| byte order | [Request and reply](#request-and-reply); the area is a byte stream |
| error behaviour | [When the read fails](#when-the-read-fails) |
| timing and ordering | [Request and reply](#request-and-reply): one read at attach, chunks in rising order |
| revision differences | `gbrick_eeprom_read`, `read_ia`, `read_board_ia` and `set_sn12_type` use the same constants in the 6.5.22 and 6.5.30 kernels, and the Fuel record table is the same in those releases' L1 images (**established**) |
| software expectations | [When the read fails](#when-the-read-fails) and [The label](#the-label) |
| pixel formats and arithmetic | Not applicable: identity text only |
| algorithms | [The board area](#the-board-area) and [The label](#the-label) |
| errata and driver workarounds | Not applicable: none seen on this path |
| board wiring | Unknown: whether the L1's `ODYSSEY` and `XIO` records are the EEPROM on the graphics board, and which L1 bus reaches it on each chassis; settled by board schematics |

## Cold read

Last read at 7141d3cf3580 on 2026-12-28: 9 gaps fixed, 4 hardware-only, listed below.

Fixed: which hosts and brick types take this path; the Fuel's component and its record; the request's byte layout; that the read loop follows the remaining count, not a short chunk; the reply shape the kernel accepts; the buffer bound; the other ways the read fails besides a bad status; field length limits; how `Laser` is computed.

Hardware-only:

- What a real V10 or V12 EEPROM holds, including the skipped byte, the two raw bytes, SGI field 3 and the version byte.
- Whether the record index is the component number on a real tower, 2U or Fuel L1 with the board fitted.
- Which brick-type character a physical Tezro reports.
- The part, address and bus wiring behind the L1's graphics record.

The QEMU model (`sgi-origami`, `bd78d032e02e`) builds identity records only for components 0 and 1 on these machines. It serves component 2 or 3 only from a record file the user supplies (`board-eeprom` or `board-record-eeprom`) and otherwise answers `-104`. An Onyx 350 model boot with a V12 prints the `NULL nic_info` alert; that a Fuel and a Tezro do the same follows from the model code (its Fuel reports class 4, so asks for component 3). This is model behaviour.

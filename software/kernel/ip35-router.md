# Router driver routines of the IP35 kernel

Also called: the NUMAlink router, the SN1 router, the Origin 3000 R-brick router, the router with part number `0x3017`,
the `RR_` registers, `router_info_s`, the IRIX router driver (`sndrv`) and router polling.

Routines of the NUMAlink router code in the IRIX 6.5.30 IP35 kernel (`6.5.30/unix.IP35`, a linked 64-bit image with DWARF). "ri +N" is byte N of the router state record (`struct router_info_s`, 704 bytes, from the debug information). Its members used here: +0 `ri_version`, +2 `ri_cnode`, +4 `ri_nasid`, +6 `ri_ledcache`, +7 `ri_leds`, +8 `ri_portmask`, +16 `ri_stat_rev_id`, +24 `ri_vector`, +32 `ri_writeid`, +40 `ri_timebase`, +48 `ri_timestamp`, +56 `ri_port[]`, +504 `ri_module`, +506 `ri_slotnum`, +512 `ri_glbl_parms[]`, +528 `ri_vertex`, +544 `ri_per_minute`, +552 `ri_hist_type`, +556 `ri_guardian`, +572 `ri_lock`, +576 `ri_vecarray`, +584 `ri_brd`, +592 `ri_name`, +600 `ri_port_maint`, +608 `ri_port_sup[8]` (previous error counts). Also used: +536 `ri_prot_conf`, +560 `ri_last_print`, +568 `ri_print` and +569 `ri_just_blink`.

The router has eight ports, numbered 1 to 8, and no window in the processor's address space: the kernel reaches its
registers with vector operations launched from the Hub (Bedrock). Register names below are those of the public Linux
SN1 router header. The chip itself (register census, reset state, routing tables, what the PROM does) is in chips:
[Router](https://github.com/jamesbraid/chips/blob/main/devices/router/README.md) and
[SN1 router](https://github.com/jamesbraid/chips/blob/main/devices/router_sn1/README.md).

- `router_init` (`6.5.30/unix.IP35`, address 0xc000000000043500, 1296 bytes, 80-byte frame): brings one router up.
  `a0` is the compact node number the router is attached through, `a1` a write identifier, and `a2` a record from the
  discovery code (`nodepda_router_info_t`): its word at +0 is the router's vertex, its doubleword at +16 the route vector to
  the router, its halfword at +4 receives the port the request arrived on, its byte at +10 holds the slot
  number and its halfword at +8 the module number; the pointer to the new state record is stored at +24. It allocates the 704-byte state record with
  `kmem_zalloc_node(0x2c0, 0x101, a0)`, stores it at
  a2 +24 and labels the vertex with it (`hwgraph_info_add_LBL`, label "_router"), and initialises the lock at ri +572
  ("routerinfolock"). It fills ri +2 with the node, ri +6 with 0xff, ri +4 with the NASID from
  `compact_to_nasid_node`, ri +32 with `a1`, ri +24 with the vector, ri +556 (`ri_guardian`) with a word from the per-node block
  reached through the pointer at absolute address -15360 (offset 0x8c80; inferred to be the node's own vertex), ri +528 with the vertex, and ri +40 and +48
  with the doubleword read from the uncached address 0x9200000001030100 (the Hub's real-time counter). It computes ri +544, the counter ticks
  in a minute, as
  1,000,000,000
  divided by (10 x the 10-bit field in bits 13:4 of the doubleword at 0x9200000001604200, plus 10) times 60 (the
  divide is guarded by a trap on zero), which reads the field as the tick period in
  10 ns units minus one (inferred), and sets ri +552 (`ri_hist_type`) to 1. Then it reads three router registers with
  `router_reg_read(ri, reg, destination)` (address 0xc0000000000427ec): register 0 into ri +16, register 0x20 into ri
  +512 and register 0x28 into ri +520. A failure on register 0 logs "Router init read failed: %v, cnode %d vec 0x%x
  err %d <%s>" through `cmn_err` and returns the error code; a failure on either of the others logs "Router init read
  failed: %v, err %d <%s>" and returns 1. The kernel flag `craylnk_bypass_disable` clears bit 0 of the stored
  register-0x20 value (after a warning "Disabling bypass on router %v" when the halfword `kdebug` is nonzero). It then
  modifies the stored values and writes them back with `router_reg_write` (address 0xc00000000004281c): register 0x20
  becomes (old with bits 19:16 cleared, bits 19:18 set, bits 8:5 cleared) with 0x140 set in it, and register 0x28
  becomes (old masked with 0xffffffff00000fff) with 0x40000000 set; a write failure logs "Router init write failed:
  %v, err %d <%s>" and returns 1. It stores bits 55:52 of the stat word, the port the request came in by, at a2 +4
  and requires the part number in bits 27:12 to equal 0x3017 (12311): otherwise it logs "Not a router, %v" and frees
  the state record with `kmem_free(ri, 704)` after clearing a2 +24, and then carries on using the freed pointer. That is a
  bug in the kernel: nothing returns early. It copies the slot byte and module halfword from a2 into ri +506
  and +504, allocates the vector array (`kmem_alloc_node(numnodes x 8)` into ri +576; assert "rip->ri_vecarray" at
  line 1131, file argument not copied), finds the router's board with `vertex_to_router_board(nasid, vertex)` into ri
  +584, builds the name (`kern_malloc_node(0x50)` into ri +592, assert "rip->ri_name" at line 1136, seeded with the
  first five bytes of the string at 0xc00000000151a390, then `board_to_path`), and, when the board exists, zeroes the
  eight 8-byte slots after the first of the board-specific block the board's pointer leads to. Then for ports 1 to 8
  it sets bit (port - 1) of ri +8 when bit 37 + 2 x (port - 1) of the stat word is set, calls
  `router_port_init(ri, port)` (address 0xc000000000042edc; a nonzero result logs "Router port init failed, cnode %d,
  %v, p 0x%x, err %d <%s>" and is returned) and clears ri +599 + port. After the ports it calls `router_set_fences`,
  `eeprom_vertex_info_set(0x200, nasid, vertex, ri +24, 0)`, stores 7 in ri +0, calls `build_router_invent_info(ri)`
  and `sndrv_attach(vertex)`, copies the kernel word `router_poll_ticks` to the word
  `p_routertick` and returns 0. When the board lookup fails it logs "Couldn't locate board structure for %v" and goes
  on to the port loop with no board. The fields it writes, by the public
  header's names: global parameters 0 gets deadlock timeout `0xc` (bits 19:16), tail value `0xa` (bits 8:5) and bypass
  enable cleared only for `craylnk_bypass_disable` (bit 0; the flag is 0 as shipped), and global parameters 1 gets
  tail-timeout wrap `0x40000` (bits 31:12). The names are inferred; the edits are established. It does not read the
  router's one-wire chip itself or poll the router once, as the 6.5.7 SN0 source does; identity comes from
  `eeprom_vertex_info_set`. Established.
- `router_print_state_specific` (`6.5.30/unix.IP35`, address 0xc000000000043c64, 504 bytes): prints the error state of
  one router, but only once for each requester. `a0` is the router state record, `a1` the opaque first argument of the
  print routine, `a2` the print routine (called as `a2(a1, format, ...)`) and `a3` a one-byte requester mask. It takes
  the record's lock at ri +572 (`mutex_spinlock`). If `a3` shares a bit with the byte at ri +568 (`ri_print`) it
  releases the lock and returns, doing nothing; otherwise it ORs `a3` into that byte, releases the lock and goes on.
  When the byte at +0x8594 of the node's per-node block is nonzero (the block is reached through the pointer at
  absolute address -15360, indexed by the halfword at ri +2; the byte says the vector unit is busy) it prints "vector
  unit busy for cnode %d.Waiting....", calls `timeout_poll` (address 0xc000000000043a94) for the node's NASID with
  0x60c020, 0x8000000000000000 and a count of 0x100, and clears that byte. It then calls a static routine at
  0xc000000000043b1c with the record, which returns 1 when there is nothing to report: it reads register 0 and, for
  each live port, the port's +8 register, and finds no reset-failed bit (bit 34 + 2p of register 0) on a live port, no
  local error (bits 35:32) and no nonzero low 34 bits in a port register. Printing continues only when it returns 0:
  it prints "ROUTER ERROR STATE:" and
  the line "/hw/module/%M/" with the module number from ri +504, reads router register 0 with `router_reg_read`
  (address 0xc0000000000427ec) and passes it, with the port mask byte ri +8, to `show_rr_status_rev_id` (address
  0xc000000000057590). Then, for each of ports 1 to 8 whose bit is set in the mask at ri +8, it reads that port's
  register at (port index + 2) & 1 shifted left 11, plus ((port index + 2) & 0xe) shifted left 15, plus 8, and calls
  `show_rr_error_status` (address 0xc0000000000573a0) with the low 34 bits of it, the port number, `a1`, `a2` and 0.
  The routine returns nothing. That per-port register is the port's status and error register
  ([fields below](#status-and-error-registers)). Established.

## Port register fences and history

- `router_set_fences` (`6.5.30/unix.IP35`, address 0xc00000000004314c, 312 bytes, 80-byte frame): trims the router's
  register 0x10 and each live port's own register so that they refer only to ports that came up. `a0` is the router
  state record (`ri`); its byte at +8 is the mask of live ports, bit (port - 1) set for each live port 1 to 8, as
  `router_init` builds it. It reads register 0x10 into the doubleword at 0(sp) with
  `router_reg_read(ri, 0x10, &value)` (0xc0000000000427ec). The results of the reads and writes are not tested. For each
  port p from 1 to 8 (`s4`, with the bit index `s2` = p - 1 and `s3` = p + 1): when bit p - 1 of the mask is clear, it
  clears bit p - 1 of the value at 0(sp) and goes on to the next port. When the bit is set it forms the register number
  `((s3 & 0xe) << 15) | ((s3 & 1) << 11) | 0x18`,
  reads that register into the doubleword at 8(sp), clears in it bit q for every q from 0 to 7 whose mask bit q is
  clear (an inner loop of eight passes, reading the mask byte at +8 each time), and writes the result back with
  `router_reg_write(ri, number, value)` (0xc00000000004281c). After the eighth port it stores the final value at 0(sp)
  as the doubleword at ri +536, writes it to register 0x10 with `router_reg_write` and returns that call's result
  (0xc00000000004327c). Register 0x10 is the protection configuration: bit p - 1 permits a reset that arrives on port p to reset this router.
  Port p's +0x18 register is its remote reset mask: bit q - 1 permits port q's resets to pass between p and q (which
  way is inferred; see [reset fences](https://github.com/jamesbraid/chips/blob/main/devices/router/behaviour.md#reset-fences)).
  The kernel only clears bits, so it narrows what the PROM set. Established.
- `router_port_hist_reselect` (`6.5.30/unix.IP35`, address 0xc000000000042f90, 268 bytes, 80-byte frame): changes the
  two-bit field in bits 19 and 18 of one router port's register and clears that port's registers at +0x20 and +0x28, doing
  the register accesses between a `setnoderun` and a `restorenoderun` call. `a0` is the router state record (its halfword at +2 is
  the compact node number), `a1` the port number and `a2` the new field value (saved at 40(sp)): 0 age, 1 link utilisation, 2 receive-queue (DAMQ) statistics, the
  public header's histogram select. It finds the node's
  private data through the doubleword at -15360 (a table of pointers indexed by node) and reads the halfword at +34198
  (0x8596) of it, the first-cpu number; when it is -1 the routine returns 22 (set in the delay slot at
  0xc000000000042fd4). Otherwise it calls `setnoderun(node)` (0xc00000000004b948) and
  keeps its result (the body of `setnoderun` was not read): the whole value at 0(sp), its upper word at 8(sp) and its bits 31 to 16 as a halfword at 12(sp). The
  port's base register number is `((n & 0xe) << 15) | ((n & 1) << 11)` for n = a1 + 1, formed in `s1`. It reads that
  register with `router_reg_read(ri, number, &value)` (0xc0000000000427ec; the result is not tested), clears bits 19 and
  18 of the value (the mask is the complement of 0xc0000, from `lui` and `nor`), ORs in `a2 << 18` and writes it back with
  `router_reg_write(ri, number, value)` (0xc00000000004281c), keeping that call's result at 24(sp). It then writes 0 to
  register `number | 0x20` and to `number | 0x28`, ignoring both results. It ends with `restorenoderun` (0xc00000000004ba50)
  on the doubleword at 8(sp), whose bytes 14 and 15 this routine never stores, and returns the result of the first
  write (exit 0xc000000000043094). The field selects what the port's histogram counters count. Established.
- `router_port_init` (`6.5.30/unix.IP35`, address 0xc000000000042edc, 180 bytes, 48-byte frame): brings one router
  port's registers to their starting state and returns the result of the first register write. `a0` is the router
  state record (`ri`) and `a1` the port number, 1 to 8 as `router_init` passes it. The port's base register number is
  `((n & 0xe) << 15) | ((n & 1) << 11)` for n = `a1` + 1 (kept in `s1`). It reads that register with
  `router_reg_read(ri, number, &value)` (0xc0000000000427ec), clears bits 19 and 18 of the value (the mask is the
  complement of 0xc0000, from `lui` and `nor`), sets 0x140000 in it (bits 20 and 18) and writes it back with
  `router_reg_write(ri, number, value)` (0xc00000000004281c), keeping that call's result in `s8`. It then writes 0
  to register `number | 0x20` and to `number | 0x28`, and reads register `number | 0x88` into the stack slot at 0(sp),
  which it does not use. No result but the first write's is tested or returned (exit 0xc000000000042f88). By the public header, bit 20 enables the histogram counters and bits
  19:18 = 1 count link utilisation; `|0x20` and `|0x28` are the two histogram registers and `|0x88` the port's error
  register in its read-and-clear form, so the read throws away whatever errors the PROM left. The header's names for
  bit 20 and the histogram registers are inferred for the silicon. Established.

## Vector unit register access

- `hub_vector_read` (`6.5.30/unix.IP35`, address 0xc0000000000473c0, 240 bytes, 80-byte frame): reads a register
  of a router through the Hub's vector (router-access) unit, but only when run on the target node. `a0` is the compact
  node number, `a1` the route vector to the router, `a2` the write identifier, `a3` the register number and `a4` the
  address for the value; `router_reg_read`
  calls it. It returns -10 (the `li s0,-10` in the delay slot at 0xc000000000047424) when the processor running it is
  not on node `a0`, otherwise the result of `vector_read_node`; the single exit is 0xc00000000004744c. It finds the
  node's data block as the doubleword at index `a0` of the table that the pointer at absolute address -15360 reaches,
  and the node's NASID as the halfword `compact_to_nasid_node[a0]` (the table at 0xc000000001647000), kept at 32(sp). Unless
  `in_panic_mode()` is nonzero it takes the block's lock at +0x8590 with `mutex_spinlock` (saving the level at 0(sp)).
  It compares the halfword at absolute address -15318 (the processor's own node number) with `a0`; on a match it
  sets the byte at block +0x8594 to 1 (in the delay slot of the call), calls `vector_read_node(a1, NASID, a2, a3, a4)` (0xc000000000046f34) and
  clears that byte after the call returns (the store is in the delay slot of the branch at the join). It then calls `in_panic_mode()` again and, when it is zero,
  releases the lock with `mutex_spinunlock(block + 0x8590, saved level)`. The busy byte at +0x8594 is the one
  `router_print_state_specific` tests. Established.
- `hub_vector_write` (`6.5.30/unix.IP35`, address 0xc0000000000474b0, 240 bytes, 80-byte frame): the write
  counterpart of `hub_vector_read`, with the same shape: the same lock, the same node test and the same busy byte,
  and a different worker. `a0` to `a3` are as for the read and `a4` is the value;
  `router_reg_write` calls it. It returns -10 (the `li s0,-10` in the branch delay slot at
  0xc000000000047514) when the processor running it is not on node `a0`, otherwise the result of
  `vector_write_node` (0xc000000000046ccc); the single exit is 0xc000000000047538. The node's data block comes from the
  table at the pointer at absolute address -15360 (index `a0`) and its NASID from `compact_to_nasid_node[a0]` (0xc000000001647000). Unless
  `in_panic_mode()` is nonzero it takes the block's lock at +0x8590 (`mutex_spinlock`, level saved at 0(sp)). When the
  halfword at absolute address -15318 equals `a0` it sets the byte at block +0x8594 to 1 (in the delay slot of the call), calls
  `vector_write_node(a1, NASID, a2, a3, a4)` and clears the byte after the call returns (the store is in the delay slot of the branch at the join). It then calls
  `in_panic_mode()` again and, when that is zero, releases the lock with `mutex_spinunlock(block + 0x8590, level)`.
  Established.
- `router_reg_read` (`6.5.30/unix.IP35`, occupies 48 bytes at address 0xc0000000000427ec): reads one router register through the Hub vector unit, for a router state record.
  `a0` is the router state record, `a1` the register number and `a2` the address that receives the value. It calls
  `hub_vector_read(halfword at ri +2, doubleword at ri +24, word at ri +32, a1, a2)` (the word at +32 is loaded in the delay slot) and returns its result. The frame is 16 bytes, and no
  instruction is branch-likely. Established.
- `router_reg_write` (`6.5.30/unix.IP35`, occupies 48 bytes at address 0xc00000000004281c): writes one router register through the Hub vector unit, for a router state record.
  `a0` is the router state record, `a1` the register number and `a2` the value. It calls
  `hub_vector_write(halfword at ri +2, doubleword at ri +24, word at ri +32, a1, a2)` (the word at +32 is loaded in the delay slot) and returns its result. The frame is 16 bytes, and no
  instruction is branch-likely. Established.
- `router_set_leds` (`6.5.30/unix.IP35`, occupies 64 bytes at address 0xc00000000004284c): writes the router's LED register when the wanted LED byte differs from the one last written.
  `a0` is the router state record. It loads the byte at ri +7 and the byte at ri +6 and returns 0 when they are equal. Otherwise it copies the byte at +7 into +6 (the store is in the delay slot of the
  call) and calls `router_reg_write(ri, 0x200, byte at +7)`, returning that result. The debug information names +7 `ri_leds` and +6 `ri_ledcache`. Register 0x200 is the first register of the router's
  first JBUS in the public header, so the write lands on whatever the board hangs there; bit p - 1 is port p's
  indicator (inferred from how `router_acquire_info` builds the byte). The frame is 16 bytes. No instruction is branch-likely. Established.

## The vector operation behind a register access

- `vector_read_node` (`6.5.30/unix.IP35`, address 0xc000000000046f34, 596 bytes) and `vector_write_node` (address
  0xc000000000046ccc, 616 bytes) run one operation on the Hub of the NASID in `a1`, with the route in `a0`, the write
  identifier in `a2`, the register number in `a3` and the value (write) or the result address (read) in `a4`. The Hub
  registers are offsets in the node's local block: parameters 0x60c000, route 0x60c008, data 0x60c010, status 0x60c020,
  read data 0x60c030 and status-clear 0x60c038
  ([Bedrock](https://github.com/jamesbraid/chips/blob/main/devices/bedrock/README.md)). Each attempt reads status-clear,
  returns -1 if status bit 63 (reply valid) is still set, polls the parameter register's bit 63 (busy) up to
  `vec_polls_r` or `vec_polls_w` times (both 256 as shipped), then writes the route, the data (a write) or the
  poison `0xdeadbeefdeadbeef` into read data (a read), and last the parameter word: register number in bits 23:3, write
  identifier from bit 32, access identifier 456 (read) or 123 (write) from bit 40, type 0 or 1 in bits 2:0. It then
  polls status bit 63 every 100 us, up to 256 times. No reply ends the attempt; after 8 attempts the result is -7, about
  205 ms after the first. A reply with status bit 62 (overrun) gives -2. Otherwise the type in bits 2:0 decides: 4, 5
  and 6 are the router's address, command and protection errors and give -4, -5 and -6; a reply with the request's type
  whose access identifier, write identifier and register number all match returns 0, anything else -3. Established.

The error numbers are the ones `net_errmsg` puts into words: -1 hardware error, -2 extra response, -3 reply mismatch,
-4 address error, -5 command error, -6 protection error, -7 timeout, -10 invalid request. Established.

## Polling, error counts and the LEDs

- `router_acquire_info` (`6.5.30/unix.IP35`, address 0xc000000000042b9c, 288 bytes): one poll of one router, under the
  lock at ri +572. Unless `ri_just_blink` is set it stamps `ri_timestamp` from the real-time counter and zeroes
  `ri_leds`. For each live port it drops the lock, calls `router_acquire_port_info(ri, port, just_blink)` and retakes
  it, adding up the results. It then masks `ri_leds` with `ri_portmask`, calls `router_set_leds` and returns the sum.
  It does not touch bypass (the 6.5.7 SN0 source turns it off around the poll). Established.
- `router_acquire_port_info` (`6.5.30/unix.IP35`, address 0xc00000000004293c, 608 bytes): reads one port's counters and
  updates its 56-byte record at ri +56 + 56 x (port - 1). Unless `just_blink`, it calls `read_rr_reg` twice, a read
  through the router's scan chain by way of the L1 and not a vector operation
  ([scan tunnel](https://github.com/jamesbraid/chips/blob/main/devices/scan/README.md)): selector 2 x port - 1 fills
  `rp_histograms[2]` (two doublewords) and selector 2 x port - 2 the port error word, stored in `rp_port_error`. A
  failed read bumps a counter and returns 1. It then updates the running error counts (`router_decode_port_errors`,
  under the lock). If `rp_excess_err` is set, it makes the port's LED bit flip (from the last value written, or in
  place on a blink pass) and returns 1. Otherwise, when `ri_hist_type` is 1, the four histogram buckets are the
  32-bit halves of the two words, low half first: bucket 3 is the total, and buckets 0 to 2 over the total, scaled to
  1024, are stored as bypass, receive and send utilisation in `rp_util`. A receive or send figure of 20 or more lights
  the port's LED bit. Established.
- `router_decode_port_errors` (`6.5.30/unix.IP35`, address 0xc00000000004288c, 176 bytes): takes the port record and
  its previous-count record (`ri_port_sup`, 12 bytes per port). For retry (bits 23:16), sequence number (bits 7:0) and
  checkbit (bits 15:8) counts of `rp_port_error`: below 255, the old total is saved as the previous count and the total
  becomes the field; at 255 (saturated) the total grows by 255 minus the previous count. Established.
- `router_check_port` (`6.5.30/unix.IP35`, address 0xc000000000042ddc, 168 bytes): turns the counts into rates since
  `ri_timebase`, count x `ri_per_minute` / elapsed ticks. Retries are checked only on an external port (the static
  routine at 0xc0000000000425a4: no board record, or a neighbour whose board is in another module), checkbit errors on
  every port. A rate above 500 a minute logs "Excessive %s (%d/min) on %s, port %d", as a maintenance event the first
  time for that port and kind (remembered in `ri_port_maint`) and a plain warning after. The result is stored in
  `rp_excess_err`. Sequence errors are not checked. The unnamed routine at 0xc000000000042e84 (`router_check_errors`
  in the debug information) runs it over ports 1 to 8. Established.
- `capture_router_stats` (`6.5.30/unix.IP35`, address 0xc000000000043284, 196 bytes): calls `router_acquire_info`,
  flips `ri_just_blink` if it was set or the poll failed, and, while `ri_print` is nonzero, runs the error check, then
  clears `ri_print` and stamps `ri_last_print` when something was reported. With `ri_print` zero it sets it back to 1
  once more than `router_print_usecs` (600,000,000, compared with a tick count) have passed. It stores
  `router_poll_ticks` (1000 as shipped), halved after a failed poll, in `p_routertick`. Nothing in this kernel reads
  `p_routertick` and the only call to `capture_router_stats` is the ioctl below, so no periodic router poll was found
  (inferred). Established for the routine.
- `router_hist_reselect` (`6.5.30/unix.IP35`, address 0xc00000000004309c, 176 bytes): does nothing when the type equals
  `ri_hist_type`; otherwise it calls `router_port_hist_reselect` for ports 1 to 8, logs failures, stores the type and
  returns 0. Established.

## Who calls in, and interrupts

`io_xswitch_widget_init` calls `router_init` for each router record on the node's list (nodepda +0x85e8), with write
identifier 0. User space
reaches a router through `sndrv_ioctl_common` on the router's hardware-graph vertex: command 1 copies the 704-byte
state record out, 2 returns its size, 14 changes the histogram type (0 to 2, and only type 1 unless `kdebug` is set) and
26 runs `capture_router_stats`. `router_get_info` (0xc000000000043a10) is the in-kernel copy of the record, under the
lock, at most 704 bytes, with error 19 for a missing vertex. Established.

The router raises no interrupt that the kernel handles. Router state is printed from `ni_port_down_reset`, the Hub's
network-interface port-down path, which calls `router_print_state` twice after `enter_panic_mode`, with requester masks
2 (PROM log) and 4 (console). `router_print_state` (0xc000000000043e5c) with a zero argument walks the node's own router
list, pointing each record at the current node with write identifier 0. A list entry with no state record makes it spin:
the walk does not advance past it. Established.

## Status and error registers

Register 0, as this kernel and `show_rr_status_rev_id` (0xc000000000057590) read it:

| Bits | Meaning |
|---|---|
| 55:52 | port the request came in by |
| 34 + 2p, 35 + 2p | link state of port p: 0 link failed, 1 did not come out of reset, 2 or 3 working |
| 35, 34, 33, 32 | local single-bit error, stuck bit, bad vector, tail error |
| 31:28 | revision (public header) |
| 27:12 | part number, `0x3017` |

A port's +8 register, as `show_rr_error_status` (0xc0000000000573a0) prints it:

| Bits | Message |
|---|---|
| 38, 37, 36, 35 | power not applied from source; output port deadlocked; received warm reset; received link reset |
| 34, 33, 32 | sender shut down at the retry limit; receiver FIFO overflow; packet for an illegal port |
| 31:28, 27:24 | deadlock timeout bits; receiver tail timeout bits |
| 23:16, 15:8, 7:0 | retry count; checkbit error count; sequence number error count |

The state printer passes only the low 34 bits, so bits 34 to 38 never appear in its output. Established (the strings
and tests in the image); the revision field's position is the public header's and inferred for the silicon.

The same routines in 6.5.22's `unix.IP35` have identical instructions apart from addresses and global offsets, so
nothing above changes between the two releases. Established. The IP27 router differs (six ports, another port stride);
see [the port block layout](https://github.com/jamesbraid/chips/blob/main/devices/router/README.md#port-block-addressing-established-per-build-the-two-builds-differ).

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Status and error registers](#status-and-error-registers) and the routines above; the full map is [SN1 router](https://github.com/jamesbraid/chips/blob/main/devices/router_sn1/README.md) |
| reset values | Unknown for this router: the kernel reads registers 0, 0x20 and 0x28 before writing them and depends on no value but the part number and link bits; a router register specification would settle the rest |
| bring-up sequence | [`router_init`](#router-driver-routines-of-the-ip35-kernel), [ports](#port-register-fences-and-history) and [the PROM's part](https://github.com/jamesbraid/chips/blob/main/devices/router_sn1/README.md#reads-during-discovery-established) |
| interrupts | [Who calls in, and interrupts](#who-calls-in-and-interrupts) |
| DMA and descriptor formats | Not applicable: the router has no descriptors or DMA; a register access is [one vector operation](#the-vector-operation-behind-a-register-access) |
| byte order | Registers are 64-bit vector values; the kernel swaps nothing |
| error behaviour | [Error numbers](#the-vector-operation-behind-a-register-access), [polling and error counts](#polling-error-counts-and-the-leds) and [status and error registers](#status-and-error-registers) |
| timing and ordering | [Vector polls and retries](#the-vector-operation-behind-a-register-access), [capture](#polling-error-counts-and-the-leds) and the locking in [register access](#vector-unit-register-access) |
| revision differences | [Status and error registers](#status-and-error-registers) (end) |
| software expectations | The routines on this page |
| pixel formats and arithmetic | Not applicable: the router carries packets |
| algorithms | [Port counts and rates](#polling-error-counts-and-the-leds) and [routing tables](https://github.com/jamesbraid/chips/blob/main/devices/router/behaviour.md#routing-table-entries-and-lookup) (this kernel never touches them) |
| errata and driver workarounds | [`router_init`](#router-driver-routines-of-the-ip35-kernel): the bypass tunable; the freed-record and list-walk bugs above |
| board wiring | Ports 1 to 8 cable to Hubs and routers ([R-brick](https://github.com/jamesbraid/chips/blob/main/platforms/bricks/rbrick.md)); LEDs behind register 0x200 (inferred) |

Checklist: complete

## Cold read

Last read at e5ee70ec5351 on 2026-12-28: 9 gaps fixed, 3 hardware-only, 4 model approximations listed below.

Hardware-only: the router's reset values; which way a port's reset mask bit reads; and whether the register 0x200
indicators are wired as the port bits suggest. Model source read: `hw/misc/sgi-sn1-router.c` on `sgi-origami` at
`bd78d032e02e`, with its manual page `sn1-router.rst`.

- Offset 0x200 is refused, so `router_set_leds` gets no reply and fails with a timeout; the kernel ignores the result.
- The model L1 does not shift the router's scan chain, so `read_rr_reg` fails and every full poll returns an error.
- Port status, error-clear and histogram registers read zero: no error count or rate message can appear.
- A refused access gets no reply, so IRIX reports a timeout (-7) where it has codes for router error replies (-4 to -6).

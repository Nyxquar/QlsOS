# QlsOS architecture (Quick Light Secure OS), state at Task 37.1

A **capability microkernel**: small, understandable, starts programs fast. This page is the *current state* in one read.
What the system is for and what v1.0.0 promises (profiles, scope, the six criteria) is in [`PROJECT.md`](PROJECT.md).
The reasoning and the numbers of every task up to 35 are in [`docs/ARCHITECTURE-LOG.md`](docs/ARCHITECTURE-LOG.md) (history, not the state: where the two disagree, this page wins).

| § | What |
|---|---|
| 1 | Rules that never bend |
| 2 | Task, handle, channel |
| 3 | System calls |
| 4 | Services: dispatcher, consoled, kbdd, atad, fsd, qbox |
| 5 | Protocols |
| 6 | Architecture-dependent places |
| 7 | Size budget: the corrected table of ceilings |
| 8 | Profiles TEST / RELEASE |
| 9 | How to check it |

## 1. Rules that never bend

1. **Everything goes through channels and handles.** No PIDs, no signals, no global names. A task can touch only what it holds a handle to.
2. **Ring 0 does only what must run in ring 0:** memory, tasks and scheduling, interrupts, handles, channels, the ELF loader. Console, keyboard, disk, file system, shell and utilities are ordinary ring-3 tasks (§4).
3. **64-bit clean.** v1.0.0 is 32-bit, but no line may assume it. Addresses are `uintptr_t`, sizes and counts `size_t`, never `long`. Anything crossing user/kernel or service/service has explicit widths and one layout on 32 and 64 bits: no pointers, no `size_t`, no bit-fields, explicit reserved fields, little-endian (`kernel/include/abi.h` pins every layout with `_Static_assert` in `-m32` and `-m64`). 32-bit facts live only in `kernel/arch/x86/` and `boot/` (§6). Fixed width on purpose: timer ticks, slot generations, flags, status codes, `lba`, on-disk and ELF32 fields. No kernel object may need libgcc (`__udivdi3` and friends: `tools/check_nolibgcc.sh`).
4. **Every limit is an error for the one task, never a crash.** Frames, handles, queue slots, derivation nodes, restarts: all bounded, all refusals change nothing.

## 2. Task, handle, channel

### Task
One address space, one 8 KiB kernel stack, a handle table, limits, a state: `READY RUNNING BLOCKED STOPPED ZOMBIE` (`UNUSED` = free slot).

- **Identity** is `task_ref_t = (slot, generation)`; the generation grows at every reuse, so a stale reference is invalid, never the next task. Userspace never sees a task id.
- **One way to wait:** `task_block(reason, arg)` (`SLEEP`, `CHAN_RECV`, `CHAN_SEND`, the IRQ wait). A blocked task gets no CPU and nobody polls it; whoever satisfies the reason wakes it. Every task death wakes all channel waiters and a waiter reaps before it checks again, so a dead peer is never slept through.
- **No parent, no `wait`, no `fork`, no `kill <pid>`.** A task is started by `spawn` and is only *known* by the handles its starter holds.
- **Death is a message.** A spawner that asks gets a **result channel**: exactly one `task_result_t` (24 bytes, §5.1), posted at the reap *after* frames, heap and slot are back, then the channel is closed. The kernel's message is always the last one.
- **Control** (stop, resume, kill) is a `TASK` handle with the right `CONTROL`.

### Handle
The only way a task names a kernel object. `handle_t` is `uint32_t`: generation (high 16) | slot (low 16); `0` is never valid.

| | |
|---|---|
| **Types** | `CHANNEL` (one endpoint), `TASK`, `MEMREG` (device memory), `IOPORT` (port range), `IRQ` (interrupt line); `TEST` exists for self-tests only |
| **Rights** | `SEND 0x01`, `RECV 0x02`, `DUP 0x04`, `TRANSFER 0x08`, `CONTROL 0x10` |
| **Table** | in `task_t`, allocated at the first install, `min(limit, 4096)` entries; default limit **64** |
| **Rights only shrink** | `dup` and every handle sent in a message or given at spawn carry the same or fewer rights (`E_WIDEN` otherwise); `DUP` / `TRANSFER` are rights, so a handle can be made "stays here" |
| **Copy, not move** | giving a handle (message, spawn) copies it; the sender keeps its own. A failed send/spawn leaves the sender's table unchanged |
| **Derivation tree** | every handle made from another is its child (pool of 128 nodes). `revoke` invalidates a handle and everything derived from it, in every table. `close` is not revoke |
| **Lifetime** | reference-counted; the last close frees the object. An endpoint dies with its last handle, a channel with both ends, a table with its task |
| **Errors** | distinct: `E_REF E_LIMIT E_NOMEM E_BAD E_TYPE E_RIGHTS E_ARG E_WIDEN E_BUSY`; lookup checks bad handle, then type, then rights |

Start-up convention: a new task holds **exactly the handles it is given** (`SPAWN_HANDLES_MAX` = 8) and nothing else, no inheritance. Their numbers arrive on the initial stack `[argc][argv…][NULL][nh][h0…]` (`start_handles()` in `user/usys.h`). Only with a result pointer the child also gets the write end of its result channel at the fixed handle `0x00010003` (right `SEND` only).

### Channel
A pair of endpoints, each a handle. What is sent on one end is received on the other.

- **Message:** 0..**64** bytes + up to **4** handles, copied into a fixed slot of the receiver's queue (`msg_t` 120 bytes on x86, 136 on x86-64). **Queue: 16 slots per endpoint per direction**; a channel is one allocation of about 3.9 KiB. Full = `CHANNEL_E_FULL`, nothing is dropped or grown. 64 bytes is the control path; bigger data is several messages (the file protocol) or, after v1.0.0, a shared-memory handle.
- **Two modes, chosen by the call:** non-blocking (`FULL` / `EMPTY` at once) and blocking (`CALL_WAIT`; no timeout). `chan_wait(handles[], n ≤ 8)` blocks until a recv on one of them would not block and returns the index; this is how a service serves a dispatcher channel and many clients with no polling.
- **Closing:** the peer's `send` returns `CLOSED`; its `recv` first delivers everything queued, then `CLOSED`. A task that dies closes its ends: that is how a client learns that a service is gone.
- **No loops:** a send that would make a channel hold itself, directly or through up to 32 channels, is refused (`CHANNEL_E_LOOP`). So reference counting is exact and freeing a chain is iterative (the 8 KiB kernel stack never depends on depth).
- **Create is all or nothing:** two free handles or `E_LIMIT`, nothing left behind.

## 3. System calls

`kernel/arch/x86/include/syscall.h` defines 24 numbers: 22 are the interface, 2 are diagnostic (`PEEK` 12, self-test crash probe; `BENCH` 36, the clock/quiet switch of the ring-3 benchmark). Integers of fixed width and `uintptr_t` pointers only; every user pointer is checked and copied.

| Group | Calls |
|---|---|
| Handles | `HANDLE_CLOSE 20`, `HANDLE_DUP 25`, `HANDLE_CTL 27` (revoke, sweep) |
| Channels | `CHAN_CREATE 21`, `CHAN_SEND 22`, `CHAN_RECV 23`, `CHAN_SEND_H 28`, `CHAN_RECV_H 29` (with handles), `CHAN_WAIT 30` |
| Tasks | `SPAWN 24` (boot-set name), `SPAWN_H 35` (program is a file, by handle), `TASK_CTL 26`, `EXIT 2`, `SLEEP 3`, `YIELD 4`, `GETPID 7` (internal) |
| Devices | `DEV_MAP 31` (MEMREG), `DEV_IO 32` (IOPORT in/out), `IRQ_WAIT 33`, `IRQ_ACK 34` |
| Debug output | `WRITE 1`, `WRITE_SERIAL 5` |

`fork`, `waitpid`, `kill`, `signal` do not exist. The ring-3 wrappers are `user/usys.h` and, for programs, the mini libc (`user/libc/`, `libqls.a`).

## 4. Services

Everything below runs in ring 3, holds only the handles it was given and can be killed and restarted without the kernel noticing.

### Who starts whom

```
kernel ──(RELEASE: reads the manifest's `src`, makes only the device handles it names)──> dispatcher
                                                                │  CHECKS the whole manifest, then starts the entries in file order
   ┌───────────────┬───────────────┬───────────────────┬──────┴───────────────────┬──────────────────┐
 consoled         kbdd        sh (one unit with kbdd)   fsd ◄── atad | ramblk      echo, count, …
 screen + ports   IRQ1+0x60   screen, keys, desk        (block backend, blk.h)      (test or product services)
                                  └─ run qbox … --grant …   (a program the shell starts with exactly the grants it names)
```

### Table

| Service | Program (ELF bytes) | Starts with | Serves | When it dies |
|---|---|---|---|---|
| **dispatcher** | `dispatcher` (9 264) | `[0]` control channel, then exactly the device handles the manifest's `src` names (it makes its own desk; the old test start is given `[1]` desk) | the shell (control), every client (desk), every service (its own channel + result channel + task handle) | its death closes every service's channel and they exit by themselves: nothing is left behind |
| **consoled** | `consoled` (2 884) | `[0]` screen MEMREG, `[1]` cursor IOPORT (send only), `[2]` channel | up to 6 clients at once on one driver | restarted by the dispatcher; clients read `CLOSED` and reconnect; cursor and colour survive in 24 spare bytes behind the screen, the history (RAM) does not |
| **kbdd** | `kbdd` (1 248) | `[0]` IRQ 1, `[1]` port 0x60, `[2]` channel to its one client | keys as 1-byte messages | restarted as one unit with `sh`; the kernel takes the keyboard back when the last handle to line 1 goes |
| **atad** | `atad` (2 752) | `[0]` ports 0x1F0..0x1F7, `[1]` port 0x3F6, `[2]` its one client (`SEND\|RECV`) | one disk, LBA28, PIO, one sector per request | the ports go back to the kernel and the channel is reset (SRST) with no code of atad; in TEST the kernel's proxy `atasvc.c` kills a silent atad after 300 ticks and repeats the request with its own driver |
| **ramblk** | `ramblk` (838) | `[0]` its one client | the same `blk.h` protocol over 64 sectors of RAM, starts blank | for a device with no disk; nothing survives it |
| **fsd** | `fsd` (15 336) | `[0]` channel to the block backend, `[1]` channel to the dispatcher | QlsFS over the file protocol; registers as `fs` | clients read `CLOSED`; files open on the dead session are gone and a request in flight may or may not have been done; a dead or silent backend (4 ticks) turns every request into `FS_E_IO` at once |
| **qbox** | `qbox` (11 388, all 7 applets) | what its starter lists: stdout (console channel), stdin (keys), desk, directory grants | one command, then exit | not a service but a program; how it ended reaches the starter as a result message |

The shell `sh` (8 196 bytes) is a client of consoled and kbdd and the *starter* of programs: `run prog [args] --grant con|kbd|dir=PATH:ro|rw`. Sizes are the stripped ELFs of this build.

### dispatcher (`user/dispatcher.c`, `user/manifest.h`)
The first ring-3 task. **The table of the system is a file of the image** (the manifest, §5.8): which services exist, how often each is restarted and which grants each gets. The kernel reads two bytes of it (`src`, length), makes exactly the device handles `src` names and sends the file in 64-byte chunks; the dispatcher checks **all** of it (`mf_parse`) and starts nothing if any entry is refused. A program without an entry is never started: no operation starts a program by name.

- **Desk:** a client asks `'G' name` (carrying its reply end); the dispatcher makes a fresh pair, gives one end to the service and one to the client, both `SEND|RECV` only, and steps out of the way. It keeps nothing per client.
- **Supervision:** one `chan_wait` over control, every service's result channel, then the desk (clients can never delay a restart). Restart with a new channel; `restarts` per entry 0 (once) … 254, 255 = for ever; the built-in test table allows 3. A service that falls more often is `ended` and answers `X,i,2`.
- **Units:** entries with the same `group` live and die together and restart with new channels after a second (`kbd` + `sh`).
- The dispatcher itself is not supervised (nothing above it exists) and there is no heartbeat for a service that hangs while still reading.

### consoled / kbdd
`consoled` is all of the VGA text console in ring 3 (clear, scroll, colours, a 100-line history, the hardware cursor moved once per message). `kbdd` is the PS/2 keyboard (US layout, Shift, Caps, E0 keys). **Neither ever waits for a client:** a full queue drops the character and counts it (`lost` in the state), so a stuck client cannot freeze a driver. One task cannot sleep on its IRQ and its channel at once, so `kbdd` notices a `'G'` or a closed client at the next key event.

### atad / ramblk / fsd
`fsd` runs the same `qlsfs.c` as the TEST kernel, compiled for ring 3, and asks its backend sector by sector (a sector = 8 messages of 64). Writes are cached and committed at `FLUSH`, `CLOSE`, or when the last handle goes; after `FLUSH` answers OK the data is on the medium, so a power cut afterwards keeps it. **A file is a channel:** `OPEN` returns a new channel to that one file as a handle in the answer; its rights (`READ`, `WRITE`) are kept by fsd and cannot be widened; closing the handle closes the file. **A directory is a capability on a subtree:** `OPEN_DIR` gives a handle whose rights are a subset of its parent's (`READ`, `WRITE`, `CREATE`, `DELETE`, `TRAVERSE`); no absolute path, no `..`, no current directory; `revoke` closes everything opened through it. Limits: `FSD_SLOTS` = 6 channels at once (sessions and files), `FSD_OPEN_MAX` = 4 files per client. Known gaps: the `fs` session itself is still the root with all rights (the shell, the tests and the dispatcher's `dir` grant use it); the release manifest has no `fs` entry yet (no storage: `ramblk` starts blank).

### qbox (`user/qbox/`)
One multi-call program, busybox style: the applet is `argv[0]` or the first argument. Applets are chosen at **build** time (`make QBOX_APPLETS="echo ls cat"`): only their sources and rows exist, so a small image carries only what it needs. Applets: `echo ls cat mkdir rm ps kill`. Contract: exit `0` ok, `1` the command failed (it said why), `2` usage, `127` no such applet; errors are `<applet>: <what>[: <arg>]` on stdout (there is no stderr). No heap, no printf, no `strerror` (`make check-qbox` forbids them for any set). `ps` shows the dispatcher's table (ID, name, state, restarts, last end) and `kill` stops a service through the dispatcher's control channel: neither knows a PID. Cost (33.7): framework 1 528 bytes, `echo` +504, `ps` +1 260, `kill` +1 064; the first applet that touches files pays about 3 KB for the file layer once (`make qbox-sizes`).

## 5. Protocols

All messages are one channel slot (≤ 64 bytes), little-endian at fixed offsets, no pointers; byte 0 (or a 16-byte header) says what it is. A message nobody understands is answered or counted, never a crash.

### 5.1 Result message (kernel → spawner), 24 bytes
`u32 kind` (1 EXITED, 2 KILLED) · `i32 code` (exit 0..255) · `i32 reason` (`SIGSEGV 11 SIGFPE 8 SIGILL 4 SIGKILL 9`: reasons, nothing is delivered) · `u32 fault_flags` (`PAGE WRITE PROT KERNEL`) · `u64 fault_addr`. Exactly one, then `CLOSED`. The spawner's end has `RECV|DUP|TRANSFER` and no `SEND`: it can be handed to a supervisor and never forged by the spawner.

### 5.2 Dispatcher
*Control (shell, byte 0):* `L` list → `S i alive name…` … `E n` · `T` status → `T i alive restarts kind code served` … `E` · `P i bytes` ping service i → `A i bytes` or `X i code` · `D i` kill i (supervision restarts it) · `U` a SEND-only copy of the desk · `Q` stop → `K k`. First message from the dispatcher: `R n` (n entries up) or `F i err`; a refused manifest: `N code entry`, nothing starts, exit 4. Unknown op: `X 0xFF 5`.
*Desk (client):* `G name…` + reply end → `O i` + the client's end of the new pair, or `X i code` (1 no such service, 2 ended, 3 could not connect, 5 not a request). *Dispatcher → service:* `C` + the service's end of a new client pair on its dispatcher channel (a message with a handle = a new client, without = the shell's ping).

### 5.3 Console (`user/console.h`)
`W text` (0..63 bytes; `\n \r \b` handled) · `C` clear · `A fg bg` · `M row col` · `V lo hi` view back/forward in the history (signed 16-bit lines, 0 = live) · `G` state (the only answered op, 20 bytes; dropped if the client's queue is full). A new client arrives as a message carrying one handle (`CON_MAXC` = 6; a full table closes the end: the client sees `CLOSED` = busy). Anything else is *bad*: nothing happens, a counter goes up.

### 5.4 Keyboard (`user/kbd.h`)
Driver → client: **text** (first byte ≠ 0, each byte one key: ASCII, or `KBD_KEY_*` 0x11..0x19 for arrows, Home, End, Delete, PgUp, PgDn) or **state** (first byte 0, 10 bytes: modifiers, lost, delivered). Client → driver: `'G'` only.

### 5.5 Block (`user/blk.h`, atad and ramblk)
`I` → `I status capacity reads writes errors timeouts` · `R lba(4)` → `R status lba`, then 8 data messages only if status is 0 · `W lba(4)` + 8 data messages → `W status lba` after the data is written and flushed · anything else → `? 1`. Status: 0 OK, 1 ARG, 2 RANGE, 3 IO, 4 TIMEOUT. One client, one request in flight, one sector per request. atad exits 0 (client closed), 7 (fewer than 3 handles), 8 (a port call or the channel broke), 9 (no usable disk).

### 5.6 File protocol (`user/fsproto.h`, `FS_PROTO_VERSION` 1)
16-byte header + ≤ 48 bytes payload: `op u8 · flags u8 (REPLY 1, MORE 2, EOF 4) · req_id u16 · status u16 · len u16 · offset u64`. An answer carries its request's op and `req_id`. One request in flight per channel; a transfer is ≤ 512 bytes in ≤ 11 messages (`fs_xfer_add`: one function for fsd and the client library). Offsets are explicit: no file position, no `SEEK` op. `status` 0 is OK; the 23 `FS_E_*` codes are pinned in the header and in a host test (examples: 1 PROTO, 3 OP, 4 NOENT, 11 ACCESS, 13 NOSPC, 17 IO). `FS_E_CLOSED` (20) is never on the wire: the library returns it when the kernel reports a closed peer.

| Channel | Ops |
|---|---|
| session / directory | `HELLO 1`, `PING 2`, `STAT 3`, `OPEN 4` (+ handle), `MKDIR 5`, `UNLINK 6`, `RMDIR 7`, `READDIR 8`, `STATFS 9`, `DEFRAG 10`, `OPEN_DIR 11`, `REVOKE 12` |
| file | `READ 0x10`, `WRITE 0x11`, `TRUNCATE 0x12`, `FLUSH 0x13`, `CLOSE 0x14` |

`OPEN` takes `rights` = `READ`, `WRITE`, `CREATE`, `TRUNC`, `EXCL`; nonsense combinations are `INVAL`; the granted rights are never wider than asked. `mtime` is seconds since 1970, or 0 = no clock.

### 5.7 qbox / `run` conventions
stdout = a console channel (missing = the kernel console), stdin = the keyboard channel, then the desk; the file session is not a handle the parent must make, it is asked from the desk by name when first needed and again after an `fsd` restart. Exit codes in §4. `run prog --grant con|kbd|dir=PATH:ro|rw` is the only way a program gets more.

### 5.8 Manifest (`manifests/release.mf` → `tools/mkmanifest.py` → `user/manifest.h`)
≤ 512 bytes: 8-byte header (magic `QMF`, version, count 1..6, `src`, length), entries `{restarts, group, name, program + words, ≤ 4 grants}`, one checksum byte. A grant is `kind, rights, argument` with kinds `self`, `mem io blk irq kb` (a copy of what the starter gave the dispatcher), `desk` (SEND only), `con:NAME` (a new client of an *earlier* service), `pair:TAG` (the two ends shared by two entries of one unit), `dir:PATH`. **The ceiling per kind is the policy** and is checked at load (`MF_E_*`): rights above the ceiling or none, a `src` the starter did not give, a pair not in exactly two entries of one unit, a bad path, a name twice. An entry gets exactly its grants, in order, as handles 0, 1, …

## 6. Architecture-dependent places

**Shared code** is `kernel/src/`, `kernel/include/`, `kernel/hal/`. It never includes a header from `kernel/arch/`, has no `#if __i386__`-style branch and reaches the CPU only through `kernel/hal/hal.h`. Everything that knows the CPU is in `kernel/arch/<arch>/` (x86 is the port, `arm` is a stub) or in `boot/`. `make check64` compiles every shared source and header twice, `-m64` (a pointer squeezed into 32 bits) and `-m32` (the real ABI); `check64-selftest` proves that a deliberate violation is caught in each mode. The five places a 64-bit or other port rewrites, and nothing else:

| Place | x86 files | What shared code sees | What a port changes |
|---|---|---|---|
| **Paging / address space** | `paging.c`, `pmm.c`, `mmap.c`, page-fault entry, user layout in `process.h` | opaque `hal_aspace_t`, `hal_aspace_create/destroy/map_region/unmap_region`, `hal_switch_address_space`; frame counts are `size_t` | 4-level tables, 64-bit physical addresses, a new user layout, canonical-address check |
| **Context switch** | `context_switch.asm`, `hal_x86.c` (`hal_new_task_stack`, `hal_irq_save/restore`, `hal_set_kernel_stack`), TSS in `gdt.c` | `hal_context_switch(uintptr_t*, uintptr_t)`; the saved SP is an opaque `uintptr_t` | callee-saved set, 8-byte slots, flags register, `TSS.rsp0` |
| **Syscall entry** | `isr.asm` (`int 0x80`), `syscall.c`, `usermode.asm` | already-decoded fixed-width integers; `hal_enter_usermode(entry, stack)` | `syscall`/`sysret`, other argument registers; the syscall ABI itself does not change |
| **ELF loader** | `elf.c`, `process.c`, `ustack.c`, `exec.c` | `process_spawn_elf_h` / `exec_spawn`, sizes `size_t`; only `spawn_elf_core` knows the ELF class | ELF32 (`EM_386`) today; a small flat relocatable image for Cortex-M / RV32 behind the same call |
| **Bootloader** | `boot/boot.asm` (BIOS, E820, two stages, kernel at LBA 3, CRC-32 checked before the jump), `entry.asm`, `link.ld` | `kernel_main()` and the memory map | long mode or a Multiboot2/UEFI entry; the image limit (**524 288 bytes**) is a property of this bootloader |

Smaller arch-dependent things, all behind the HAL: devices (VGA, PS/2, serial, PIT, PIC, ACPI, RTC, PCI, ATA through `hal_console_*`, `hal_input_*`, `hal_timer_*`, `hal_pci_list`, `hal_disk_*`, `hal_poweroff`); idle, watchdog and reset (34a.5); "a user task" and "what protects it" in the HAL's words (34a.4, so an MPU port needs no MMU words); the TEST-only shell commands and self-tests (`shell_x86.c`, `selftest_x86.c`); the spawn loop of the benchmark (`bench_x86.c`).

**To add something arch-dependent:** put the code in `kernel/arch/<arch>/`, declare the smallest possible function in `hal.h` (opaque pointers, `uintptr_t`/`size_t`, no register names), implement it for every port (an empty stub is fine). Never `#if` the CPU in shared code: under the other width the compiler skips the branch and it is never checked. The user/kernel and user/service border layouts (goal 34v: the inventory is the `abi-list` of the log) are checked by `make check-abi`.

## 7. Size budget: the corrected table of ceilings

**What is counted:** text + rodata + data of every kernel object of that profile, **without** the embedded user programs (`userbins.o`), the self-tests (`selftest_x86.o`), the `*_dbg` objects and `.bss` (heap arena and page tables are RAM, not image). `make ksize [ARCH=x86|arm] [PROFILE=test|release]` prints it, the ceiling and the headroom, and fails above the ceiling.

**The only place with ceiling numbers is `kernel/ceilings.mk`** (`KCEIL_<arch>_<profile>`, `KCEIL_RELEASE = 65536`). A cell nobody wrote is an error, never a fallback to another cell. The table below is compared by `make test-ksize-doc` with `make ksize`: change it together with the cell.

<!-- ksize-table -->
| ARCH | PROFILE | size | ceiling | headroom |
|---|---|---|---|---|
| x86 | test | 79784 | 80384 | 600 |
| x86 | release | 40038 | 65536 | 25498 |
<!-- /ksize-table -->

| ARCH \ PROFILE | test ceiling | release ceiling | Measured |
|---|---|---|---|
| x86 | **80 384** (only goes down) | **65 536** | test 79 784 (shared core 40 049 + x86 part 39 735), release 40 038 (16 346 + 23 692) |
| arm | 65 536 | 65 536 | not measured (no cross toolchain where this was written) |

**The descent of the TEST ceiling.** After a task that frees bytes: ceiling = measured size rounded **up to 256**, plus **512** for the next task. `make test-ksize-doc` fails if the room is above 1 024 (a loose ceiling protects nothing) or negative. History: 85 248 (goals 31–34a) → 83 712 (34b.4) → 81 408 (35.1, the benchmark left ring 0) → **80 384** (35.3, the size pass). TEST meets RELEASE at 65 536 only when the ring-0 shell, file systems and disk driver leave the TEST kernel; the v1.0.0 gate is the **RELEASE** number, so TEST need not (and cannot) be under 64 KiB. Over the release ceiling the fallback is **R1**: config flags for mouse, PCI listing, RTC, ACPI, then more services. RELEASE is far from it (headroom 25 498).

**The second budget: the image.** The bootloader reads the whole image, CRC-32 checks it and refuses more than **524 288** bytes. This is the limit that bites first:

| Image | Bytes | Of 524 288 | Left |
|---|---|---|---|
| `kernel-x86.bin` (TEST) | 521 492 | **99.5 %** | **2 796** |
| `kernel-x86-release.bin` | 220 300 | 42.0 % | 303 988 |

The TEST image carries the in-kernel self-tests and every test program, so **any new test is paid for out of those 2.8 KB**; `make test-35` and `make test-36-1` fail above the limit. Rule from Task 20.3, still valid: a new check gets its text only through the macro (the text is compiled in only with `TEST_MSGS=1`), and a kernel file that is not on the task-switch or spawn path goes on the `-Os` list in the Makefile.

**What the old numbers got wrong** (all of them stay in the log; none is the state): the ceilings 98 304, 76 544 and 69 632 of the first stages; 85 248 and 83 712 for TEST; 55 296, 52 736 and 46 336 for RELEASE (a ratchet of measured sizes: RELEASE has carried 65 536 since 33.9 and none of the temporary raises of 24.1–29.3); the "target 64 KiB" read as a TEST target (it is RELEASE only); a TEST image of 491 536 bytes (93.8 %): it is 521 492 now; a kernel size that included the benchmark and the self-tests.

**Sub-budgets that still hold** (what a feature may cost in ring 0): handles ≤ 4 KiB, channels ≤ 6 KiB, spawn + result channel + task control ≤ 5 KiB. A number is raised only on purpose, with the reason in the commit, never by accident.

## 8. Profiles TEST / RELEASE

`PROFILE ?= test`; `make PROFILE=release` defines `-DQLS_RELEASE`, builds `*.rel.o` objects (never mixed with the TEST ones: both can sit in one tree) and links `kernel-x86-release.elf` into `disk-release.img`. The asm objects, the user programs and `userbins.o` are shared.

| | **TEST** (default) | **RELEASE** (the v1.0.0 gate) |
|---|---|---|
| Purpose | develop, self-test, regress, benchmark | the product image |
| Ring-0 shell and its test commands | yes (`shell.c`, `shell_x86.c`) | **no**; `sh` is a ring-3 program |
| Self-tests, `*_dbg` | yes (`selftest_x86.c`, `consvc_dbg`, `kbdsvc_dbg`) | no |
| File systems in ring 0 | `vfs`, `ramfs`, `qlsfs`, `fs`, `initrd` | none (`fsd` in ring 3, if the manifest starts it) |
| Disk driver in ring 0 | `ata.c` + the proxy `atasvc.c` (fallback for atad) | none (`hal_disk_*` are stubs); `atacap.c` stays: it only grants atad its ports |
| Console / keyboard | kernel services `consvc.c`, `kbdsvc.c`, the lend path, kernel `keyboard.c`, `vga.c` | consoled and kbdd are the only owners; `vga.c` is the panic minimum; `keyboard.c`, `lend.c`, `caps.c`, `mouse.c` are not built |
| `bench` | the ring-3 program `user/bench.c` (no kernel part) | the same program |
| Boot | `kernel_main` → ring-0 shell; `dispatcher start` starts the built-in table for tests | `kernel_main` → `arch_release_run()` → the dispatcher in manifest mode (`argv[1] = "mf"`) |
| Manifest | built-in static table | `manifests/release.mf` (`console`, `kbd` + `sh` as one unit); `make PROFILE=release MANIFEST=headless` builds `headless.mf` (no screen, keyboard or IRQ handle at all; starts `echo`, `count`) |
| Serial markers | n/a | `release: ring 3 ok`, then `release: dispatcher up (manifest ok)` |
| `ksize` | 79 784 of 80 384 | 40 038 of 65 536 |
| Image | 521 492 of 524 288 | 220 300 of 524 288 |
| Guarded by | everything runs here, the old tests unchanged | `make check-release`: no object and no symbol of the dropped files in the link or in the ELF (`vfs_ ramfs_ qlsfs_ atasvc_ selftest shell_run initrd_ bench_ caps_ mouse_ consvc_dbg kbdsvc_dbg` …) |

**Benchmark (Task 35, `bench/RESULTS.md`).** Median of 7 boots, QEMU without KVM: spawn 326 µs (TEST) / 375 µs (RELEASE); spawn + exit 458 / 537 µs; IPC round trip 71.7 / 58.4 µs; RAM at idle 3.03 MB / 2.33 MB; one blocked task 40 960 bytes. `bench/baseline.json` is the baseline; `make test-bench-compare` fails on a regression above `BENCH_MAX_WORSE` % (default 25) and on any size above the baseline. Known and accepted: `boot_to_shell_us` is slower than Task 7's (the start now includes vfs, initrd, demos and the platform): it is tracked through the baseline, not a defect.

### Disk layout (Task 37.1)

The disk of a real machine is a partition table (4 entries), a two-stage loader, **two kernel slots A and B** with a flag that says which one is active, and a QlsFS partition. Sector 0 = stage 1 + table, LBA 1..4 = stage 2, LBA 5 and 6 = the two copies of the Boot Control Block (`QBCB`, `seq`, `active`, CRC-32), LBA 2048 = slot A, LBA 4096 = slot B (1 MiB each: a header with the kernel's size and CRC-32, then the kernel), LBA 6144 = QlsFS (type `0x7F`). The loader boots the active slot, falls back to the other one when it is bad (header, size, a dead sector, CRC-32) and halts with `NO KERNEL` when both are; it never writes. The flag is written older-copy-first, so a power cut leaves the old or the new one. Kernel limit per slot = the loader's (524 288 bytes: TEST 521 492, RELEASE 220 300). Full page: [`docs/DISK-LAYOUT.md`](docs/DISK-LAYOUT.md); the builder is `tools/mkab.py`; `make ab.img`, `make test-ab-host test-ab-emu test-ab`, closing command `make test-37-1`. The 27.1 floppy layout (`disk.img`) stays for the tests of goals 1-36: it is the same `boot/boot.asm`, built without `-DLAYOUT_AB`. Not yet: `atad`/`fsd` still address the disk from sector 0, so QlsFS does not use its partition until 37.2.

## 9. How to check it

| Command | What it proves | QEMU |
|---|---|---|
| `make test-arch-doc` | this page: every section and service is there, the ceilings equal `kernel/ceilings.mk`, the image limit equals the Makefile's, the syscall count equals `syscall.h` | no |
| `make test-ksize-doc` | the table in §7 equals `make ksize` of both profiles; TEST room is 0..1024 | no |
| `make check64 check64-selftest check-abi` | 64-bit clean in both widths, the border layouts | no |
| `make test-release-smoke` | the RELEASE image boots to `sh>` and runs `qbox echo` | yes |
| `make test-37-1` | task 37.1: the disk layout (`docs/DISK-LAYOUT.md`): image, loader code on an emulator, QEMU boot of both slots and every damage, + the host checks of this table | **yes** |
| `make test-36-1` | all of the above + `test-ksize-ceil`, both images against the bootloader's limit, then the smoke test | **yes** |
| `make test-35` | the full regression of goal 35 (long) | yes |
| `make test-demo-doc` `make test-links` | the demo page and its reference against the code; links, `make` targets and quoted sections of README, PROJECT, ARCHITECTURE and `docs/DEMO.md` | no |
| `make demo` | the scenario of `docs/DEMO.md` against `demo/demo.ref` (release image on the screen, then self-tests) | yes |
| `make test-readme` | `README.md` against the code (targets, files, toolchain, directories) | no |
| `make test-project-doc` | `PROJECT.md` against the code (sections, block commands, numbers, files) | no |
| `make test-block-A` … `test-block-F`, `make test-criteria` | the six criteria of v1.0.0, one block each (see `PROJECT.md` §4) | yes (long) |

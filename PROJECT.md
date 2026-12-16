# QlsOS (Quick Light Secure OS): what it is for, and what v1.0.0 promises

State at **Task 37.1**. This page is the *promise*; [`ARCHITECTURE.md`](ARCHITECTURE.md) is *how it is built now* and [`docs/ARCHITECTURE-LOG.md`](docs/ARCHITECTURE-LOG.md) is the history. Where a number is on both pages, `make test-project-doc` makes them agree.

| § | What |
|---|---|
| 1 | Positioning |
| 2 | Device profiles: PC with a screen, headless IoT |
| 3 | What is NOT in v1.0.0 |
| 4 | The six criteria of v1.0.0 and the seventh |
| 5 | Known gaps |
| 6 | Roadmap |
| 7 | How to check it |

## 1. Positioning

**A safe, small, understandable system with fast program start.**

- **Safe.** A capability microkernel. A program can touch only what it holds a handle to; rights only shrink; there are no PIDs, no signals, no global names, no fork. Every limit (memory, handles, queue slots, restarts) is an error for that one task, never a crash. Console, keyboard, disk, file system, shell and utilities are ordinary ring-3 tasks that can die and be restarted.
- **Small.** The kernel of the product (`PROFILE=release`) must stay within **65 536** bytes for the shared core plus one port's architecture part, on every platform. Today: **40 038** bytes on x86. The whole release image is 220 300 bytes. The gate is a number, checked by `make ksize PROFILE=release`.
- **Understandable.** One page of rules and one page per subject: a task, a handle, a channel, eight system calls that matter, six services. Code is 64-bit clean even though v1.0.0 is 32-bit; shared code never names a CPU (`kernel/hal/hal.h` is the only door).
- **Fast start.** A program is a spawn of an ELF or a flat image with exactly the handles it is given. Order of magnitude on QEMU without KVM: spawn in hundreds of microseconds, one IPC round trip in tens (`bench/RESULTS.md` has the table and the spread; the numbers are a regression baseline, not a promise about hardware).

Who it is for: people who want to read the whole system in a day, and devices that must be safe with little code and little RAM (RAM at idle about 2.3 MB on x86 in the release profile).

## 2. Device profiles

Two shapes of one system. They share the kernel; they differ only by the **manifest** (`manifests/*.mf`, checked by the dispatcher at start: a program without an entry is never started).

### PC with a screen
- **Hardware today:** x86 32-bit, BIOS boot (two-stage loader, CRC-32 of the kernel checked before the jump, E820 with a fallback), VGA text mode, PS/2 keyboard, one ATA disk (LBA28, PIO). QEMU is the reference; the loader and the memory map are exercised for 32 MB to 3 500 MB of RAM (`make test-hw`) and for a USB stick image (`make usb.img`, `tools/usb-write.sh`).
- **Manifest:** `manifests/release.mf` = `consoled` (screen) + `kbdd` and `sh` as one unit (keyboard and ring-3 shell) + `qbox` programs started by `sh`: `run qbox ls --grant dir=/:ro`.
- **Build / run:** `make PROFILE=release` makes `disk-release.img`; `make test-release-smoke` boots it to the `sh>` prompt and runs `qbox echo`.

### Headless IoT
- **Hardware today:** the same x86 image without screen, keyboard or interrupt handles; logs go to the serial port or nowhere. The kernel makes no device handle that the manifest does not name.
- **Manifest:** `manifests/headless.mf` = no `consoled`, no `kbdd`, no `sh`; it starts only its own services (the test one starts `echo` and `count`).
- **Storage:** `fsd` over a block backend: `atad` when there is a disk, `ramblk` (RAM, blank at every start) when there is none. Writes are cached, committed at `FLUSH`/`CLOSE` and kept away from needless wear; a power cut leaves the file system consistent (`make test-powercut`).
- **Build / run:** `make PROFILE=release MANIFEST=headless`; `make test-release-headless` boots it and checks that nothing is drawn.
- **Honest limit:** the IoT *processors* (Cortex-M, RISC-V RV32, AArch64) are block G, after the v1.0.0 tag (§6). v1.0.0 proves the headless *shape* of the system on x86.

## 3. What is NOT in v1.0.0

| Not there | Why / when |
|---|---|
| Any CPU but x86 32-bit | AArch64, RISC-V RV32, RV32 without an MMU (PMP) and ARM Cortex-M are block G, tasks 40-43, only after the tag. x86-64, RISC-V RV64, MIPS and WebAssembly as kernel ports are not planned at all. The code is prepared (HAL, `check64`, `check-abi`), no port is started |
| GUI, graphics, mouse | not in the plan (the screen is a text console service) |
| SMP | one CPU; after v1.0.0 (multikernel: one scheduler per core, talking by channels) |
| Network, TLS, update over a network | after v1.0.0 (a service, like the others) |
| POSIX, `fork`, `wait`, signals, PIDs, `kill <pid>` | never: they contradict the model. After the tag a POSIX *subset* can sit on top of channels. v1.0.0 has its own mini libc (`user/libc/`) |
| Users, passwords, login | there are none: authority is the handles a task holds |
| Secure boot | the x86 loader is real-mode assembler and checks a CRC-32 only. The update service (37.7) may verify an Ed25519 signature (verify only, switched on in the manifest); a direct write to the disk bypasses it |
| NX bit, PAE | x86 32-bit without PAE cannot forbid executing data; only the kernel's pages are unreachable from ring 3 |
| Shared memory between tasks, timeouts on a blocking `recv` | messages are ≤ 64 bytes; bigger data is several messages. After the tag |
| Tickless idle, power management, GPIO, I2C, SPI, USB as streams, orthogonal persistence | after v1.0.0 |

## 4. The six criteria of v1.0.0 and the seventh

**The six criteria = the six blocks A-F of the task list, inclusive.** A block is closed only when its own command is green *and* the one-line meaning below is true. Each command is `make test-block-A` … `test-block-F` (it chains the closing commands that already exist; the Makefile shows the exact list).

| # | Block | Tasks | What closing it means | Command | State |
|---|---|---|---|---|---|
| 1 | **A** Preparation | 1-8c | signals gone, slot generations, per-task limits, a page fault kills only its task, one blocking mechanism, baseline numbers, `check64` | `make test-block-A` | closed |
| 2 | **B** Handles and channels | 9-15 | handle table, close/dup (rights only shrink), channels in both modes, handles in messages, the last close frees everything | `make test-block-B` | closed |
| 3 | **C** Spawn and task control | 16-21 | spawn with handles, result channel instead of `wait`, control handle, revoke, `fork` and `wait` removed | `make test-block-C` | closed |
| 4 | **D** System in userspace | 22-28 | dispatcher, console and keyboard as services, ring-3 shell with `--grant`, `caps`, bootloader robustness, regression of cleanup and refusals | `make test-block-D` | closed |
| 5 | **E** Disk and programs | 29-34c | disk as a capability, QlsFS, file protocol, mini libc, `qbox`, directory capabilities and the manifest, HAL memory interface, `ARCH=`, fixed ABI layout | `make test-block-E` | closed |
| 6 | **F** Release | 35-37 | numbers table and no-regression gate, documents, ISO and installer, A/B slots, watchdog, signed update, release image without tests | `make test-block-F` | **open**: 35, 36.1-36.4 and 37.1 done; 37.2-37.8 are not |
| 7 | **Overkill** | 39 | peak loads, the strongest attacks, attempts to crash the system; three runs with different seeds | `make test-overkill` (planned, task 39; on Windows `overkill.bat` only calls it) | not started |

How the tags follow:

1. **Six criteria green + `make ksize PROFILE=release` ≤ 65 536 + a release image with no tests + `make test-release-smoke`** → tag `v1.0.0-rc1` (task 38).
2. **Seventh criterion green** (`make test-overkill`, three runs in a row; after any fix the whole run starts again) → tag `v1.0.0` (task 39). No tag without it.

`make test-criteria` runs the six in order and stops at the first red one. The commands are new in 36.2: a block counts as closed in the table above because its goal was closed when it was done; run its block command once on the current tree before relying on the word. `make test-block-F` fails on purpose until task 37 brings `test-release-image`, `test-install` and `test-update`: it says so and does not pretend.

## 5. Known gaps

Open on purpose or not yet closed; each is also written where it matters.

- **The TEST image is at 99.5 % of the bootloader's limit** (521 492 of 524 288 bytes, 2 796 left; RELEASE is at 42 %). A new in-kernel test must be paid for out of that, or tests move out of the kernel image, or the limit changes (`ARCHITECTURE.md` §7).
- **The `fs` session is root** (all rights) and **`manifests/release.mf` has no `fs` entry**: the shipped manifest has no storage yet; the shell, the tests and the dispatcher's `dir` grant use that session.
- **A service that hangs while still reading its channel is not noticed**: there is no heartbeat. Task 37.6 adds it with the hardware watchdog.
- **The bootloader does not verify signatures** (§3). The update path is protected, a raw disk write is not.
- **`boot_to_shell_us` is slower than Task 7's number** (the start now includes more); it is tracked by the baseline (`make test-bench-compare`), not hidden.
- **WSL1 cannot run 32-bit host programs**: `make test-aspace-host` skips there; WSL2 or a Linux host runs it.
- **The ARM port is a stub**; its ceiling is not measured. Block G (§6) replaces it.
- **Sizes of the user ELFs in `ARCHITECTURE.md` come from one build**; on another toolchain they differ by alignment. The kernel's `ksize` is what is gated.
- **No automated test runs on real hardware.** Goal 27 prepared for it; 37.8 repeats it with the installer image and a checklist.

## 6. Roadmap

**To v1.0.0** (in this order, one subtask at a time):
- 36.2 this page · 36.3 `README.md` (done: build in WSL, run in QEMU, tests, tree) · 36.4 `make demo` (done: boot, `run --grant`, a refused grant, `ls`/`cat`, kill a service and watch it restart, `caps`/`ps`; the A/B update scene is printed as planned until 37.7) with its reference `demo/demo.ref` and the script [`docs/DEMO.md`](docs/DEMO.md).
- 37 ISO and installer (**37.1, 37.2 done**: `make iso`, a bootable hybrid ISO (El Torito + disk), `make test-37-2`; the disk layout, partition table, two-stage loader, slots A/B and the flag, QlsFS partition: [`docs/DISK-LAYOUT.md`](docs/DISK-LAYOUT.md), `make test-37-1`; next: A/B kernel slots, installer as a ring-3 task, heartbeat and watchdog, signed update, release image without tests, second real-hardware test).
- 38 `v1.0.0-rc1` · 39 `make test-overkill` · tag `v1.0.0`.

**After the tag - block G, platforms** (a port does not start until the tag; shared code is never changed for a port; each port ≤ 65 536 bytes; steps a-e of one template): 40 ARM AArch64 (first 64-bit platform) → 41 RISC-V RV32 → 42 no-MMU mode (RV32 in M-mode with PMP) → 43 ARM Cortex-M (the smallest target and the main IoT one).

**Later, in this order of interest** (described short, planned in detail when reached): SMP (multikernel); POSIX subset over channels, an SDK and a WASM runtime as a ring-3 service; network (TCP/IP, TLS, update over the network), orthogonal persistence, USB as streams; GPIO/I2C/SPI as device handles, tickless idle, power management, mandatory signed images and secure boot from port 43.

## 7. How to check it

| Command | What it proves | QEMU |
|---|---|---|
| `make test-readme`, `make test-demo-doc`, `make test-links` | `README.md`, the demo page and its reference, and the links and make targets of all four pages, against the code | no |
| `make demo` | the demo scenario against `demo/demo.ref` | yes |
| `make test-project-doc` | this page against the code: sections, the six rows and their commands exist in the Makefile, the ceilings and sizes equal `kernel/ceilings.mk` and `ARCHITECTURE.md`, every named file exists | no |
| `make test-36-2` | `test-project-doc` + everything of `make test-36-1` (page of 36.1, `check64`, `check-abi`, both ksize ceilings, both images under the bootloader's limit, the release smoke) | yes |
| `make test-block-A` ... `make test-block-F` | one block each (§4) | yes (long) |
| `make test-criteria` | blocks A-F in order | yes (very long) |
| `make test-overkill` | the seventh criterion (planned, task 39) | yes |

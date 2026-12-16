# QlsOS (Quick Light Secure OS)

A capability microkernel for x86 (32-bit) written in C: **safe, small, understandable, fast to start a program.** Everything above the kernel (console, keyboard, disk, file system, shell, utilities) is an ordinary ring-3 task that can die and be restarted.

- What it is for, what v1.0.0 promises, what it does not: [`PROJECT.md`](PROJECT.md)
- How it is built, the rules, the protocols, the size budget: [`ARCHITECTURE.md`](ARCHITECTURE.md) (history of every task: [`docs/ARCHITECTURE-LOG.md`](docs/ARCHITECTURE-LOG.md))
- Benchmark table: [`bench/RESULTS.md`](bench/RESULTS.md)
- The five-minute demo scenario: [`docs/DEMO.md`](docs/DEMO.md) (`make demo` plays it)

| § | What |
|---|---|
| 1 | Build in WSL |
| 2 | Run in QEMU |
| 3 | First minutes in the system |
| 4 | Profiles and build switches |
| 5 | Tests |
| 6 | Commands |
| 7 | Repository layout |
| 8 | If something goes wrong |

## 1. Build in WSL

You need Linux (WSL2 or WSL1 on Windows, any Debian/Ubuntu works): `nasm`, `gcc` and `make` to build; `qemu-system-x86` and `python3` to run and test.

```sh
sudo apt-get update
sudo apt-get install -y nasm build-essential qemu-system-x86 python3
cd /path/to/QlsOS          # the folder with Makefile; on Windows: /mnt/c/Users/<you>/...
make                       # builds disk.img (the kernel + the boot sectors) and disk_data.img
make ksize                 # prints the kernel size, its ceiling and the headroom
```

If gcc complains that 32-bit headers are missing, also `sudo apt-get install gcc-multilib`. Keep the sources with LF line endings (a CRLF checkout breaks `build_and_run.sh`).

From Windows without opening a terminal: `run.bat` (build in WSL, QEMU window through WSLg) or `run_wsl1.bat` (build in WSL1, QEMU for Windows started from Windows; `winget install SoftwareFreedomConservancy.QEMU`). Both write their logs to the `logs` folder next to them; `last-errors.log` is the first place to look.

## 2. Run in QEMU

| Command | What happens |
|---|---|
| `make run` | boots `disk.img` in a QEMU window (needs a display: WSLg or an X server) |
| `make run-headless` | no window; the kernel's log and test output go to your terminal (serial) |
| `make run-q35` | the same on the `q35` chipset (to be sure nothing depends on one machine type) |
| `make debug` | QEMU waits for gdb on port 1234 (`-s -S`) |
| `make PROFILE=release run` | boots the **release** image: only what the product has, `sh>` through the ring-3 dispatcher |
| `make PROFILE=release MANIFEST=headless` | builds the headless release image (no screen, keyboard or shell); `make test-release-headless` boots it |
| `make ab.img` | the A/B disk of task 37.1: partition table, two kernel slots with a flag, a QlsFS partition (`docs/DISK-LAYOUT.md`); `make ab-info`, `make ab-active SLOT=b` |
| `make iso` | the bootable hybrid ISO of task 37.2 (`qlsos.iso`; `make PROFILE=release iso`): El Torito for a CD-ROM, the same file as a disk or stick with `dd`; pure Python, offline; `make run-iso`, `make test-37-2` (`docs/DISK-LAYOUT.md` section 10) |
| `make usb.img` | a disk image with a partition table for a USB stick; `make usb-write DEV=/dev/sdX` writes it (it refuses anything that looks like your own disk) |

## 3. First minutes in the system

**TEST profile (the default)** boots into the ring-0 kernel shell. `help` lists the topics (`basic`, `files`, `programs`, `system`, `tests`, `keys`); `help all` prints everything. Every self-test is a shell command, for example `handletest`, `channeltest`, `chantest`, `freetest`. `dispatcher start` starts the built-in table of services; `dispatcher list` shows it.

**RELEASE profile** boots straight to the ring-3 shell `sh`:

```
sh> help
sh> echo hello
sh> run qbox echo hi --grant con:s
sh> run qbox ls --grant con:s --grant dir=/:ro
```

`run PROG [args] [--grant ...]` starts a program with **exactly** the handles you name: `con` (the screen), `kbd` (the keys), `dir=PATH:ro|rw` (a directory of the file service). A program without a grant cannot print, read keys or open a file. That is the point of the system: authority is what you hold, nothing else.

## 4. Profiles and build switches

| Switch | Values | Meaning |
|---|---|---|
| `PROFILE` | `test` (default), `release` | `release` = no ring-0 shell, no self-tests, no ring-0 file systems or disk driver; this is the product and the one with the 65 536-byte gate |
| `MANIFEST` | `release` (default), `headless` | which table of services the dispatcher starts (`manifests/*.mf`) |
| `ARCH` | `x86` (default) | for `make ksize` / `make check64`; unknown = an error |
| `QBOX_APPLETS` | `"echo ls cat ..."` | which `qbox` commands are built in (a small image carries only what it needs) |
| `TEST_MSGS=1` | after `make clean` | compiles in the text of every check (+26 KiB); the default prints only failures as line numbers |

Two numbers decide whether a change is allowed: the kernel's size (`make ksize`, ceilings in `kernel/ceilings.mk`) and the size of the whole image (the bootloader refuses more than 524 288 bytes). `make clean` removes everything built.

## 5. Tests

Two kinds. **Host** tests (no QEMU) compile the real kernel sources against a fake machine under AddressSanitizer. **QEMU** tests boot the image with no window, type a shell command through the QEMU monitor, wait for `NAME: ALL PASS (N checks, 0 failed)` on the serial port and exit non-zero on a failure, a hang or a crash. The full list of targets: `make list-tests`.

| What you want | Command |
|---|---|
| The pages of rules still match the code, links and targets are whole | `make test-arch-doc`, `make test-project-doc`, `make test-readme`, `make test-demo-doc`, `make test-links` |
| **The demo** (boot, grants, restart, caps) against its reference | `make demo` (`make demo-list` prints the scenes without QEMU) |
| Code is 64-bit clean, layouts fixed | `make check64 check64-selftest check-abi` |
| Kernel size against its ceiling, both profiles | `make ksize PROFILE=test`, `make ksize PROFILE=release`, `make test-ksize-ceil test-ksize-doc` |
| The release image boots to `sh>` and runs `qbox` | `make test-release-smoke` |
| One self-test (or several, in order) in QEMU | `python3 tests/qemu_cmd.py handletest chantest` |
| Speed and size against the baseline | `make test-bench`, `make bench-table`, `make test-bench-compare` |
| Pulling the power at random points | `make test-powercut` |
| Odd machines (RAM from 32 MB, no UART, USB stick, damaged image) | `make test-hw test-boot test-usbimg` |
| **One block of the release criteria** | `make test-block-A` ... `make test-block-F` |
| All six blocks | `make test-criteria` |
| The closing command of the last task | `make test-36-4` (it includes `test-36-3`, `test-36-2` and `test-36-1`) |

The tests by subject, each closing one goal:

| Subject | Host | QEMU |
|---|---|---|
| Handles, channels, freeing | `test-handle-host test-channel-host test-chanxfer-host test-free-host` | `test-chan test-chanxfer test-chanblock test-free` |
| Spawn, results, task control, revoke | `test-spawn-host test-result-host test-taskctl-host test-revoke-host test-task-host` | `test-spawn test-result test-ctl test-spawnchan` |
| Cleanup and refusals (bombs, daemons) | `test-close-host test-family-host` | `test-close test-bomb test-daemon` |
| Dispatcher, console, keyboard, shell | `test-console-host test-kbd-host test-irq-host test-caps-host` | `test-dispatcher test-console test-consoled test-kbd test-sh test-run test-caps` |
| Disk (atad), QlsFS | `test-ata-host test-atacap-host test-qlsfs-host` | `test-atad test-ataswitch test-ataclose test-qlsfs test-ata-all test-qlsfs-all` |
| File protocol and file service | `test-fsproto-host test-fsd-host` | `test-fsd test-fsclose test-spawnimg test-fsproto` |
| Directory rights, manifest | `test-fsperm-host test-manifest-host` | `test-fsperm test-fsgrant test-fsrevoke test-manifest` |
| Mini libc, `qbox` | `test-string-host test-printf-host test-mem-host test-libc-svc-host test-qbox-host` | `test-libc test-qbox test-utils` |
| Memory interface of the HAL, idle | `test-aspace-host test-mmap` | `test-aspace test-hal-spawn test-hal-idle test-hal-final` |

## 6. Commands

| Where | Commands |
|---|---|
| Kernel shell (TEST) | topics of `help`: `basic` (`help clear echo uptime bench date dmesg`), `files` (`mount ls write cat rm mkdir df defrag format exec`), `programs` (`ps caps bg ...`), `system` (`frames lspci mouse reboot shutdown`), `tests` (the self-tests), `keys`; `dispatcher start\|list\|status\|kill I\|ping I TEXT\|stop` |
| `sh` (ring 3, both profiles) | `help`, `echo`, `clear`, `exit`, `run PROG [args] [--grant ...]` |
| `qbox` (a program, started by `run`) | `echo`, `ls`, `cat`, `mkdir`, `rm`, `ps`, `kill`. Exit code `0` ok, `1` failed (it says why), `2` usage, `127` no such command. `ps` lists the dispatcher's services; `kill` stops one through its control handle (supervision restarts it) |
| Tools | `tools/crc32.c` (builds the CRC-32 tool for the image), `tools/usb-write.sh`, `tools/mkab.py` (the A/B disk), `tools/mkmanifest.py` (manifest to binary), `tools/bench_table.py` |

## 7. Repository layout

| Path | What is in it |
|---|---|
| `boot/` | `boot.asm`: the two-stage BIOS loader (LBA/CHS reads with retries, CRC-32 of the kernel checked before the jump; `-DLAYOUT_AB`: partition table, flag, slots A/B) |
| `kernel/src/` | shared kernel code: tasks, handles, channels, heap, devices, and (TEST only) the ring-0 shell and file systems |
| `kernel/include/` | shared headers (`abi.h` pins every layout that crosses a border) |
| `kernel/hal/hal.h` | the only door from shared code to the CPU |
| `kernel/arch/x86/` | the x86 port: paging, interrupts, context switch, syscall entry, ELF loader, drivers, self-tests; `arm` is a stub |
| `kernel/ceilings.mk` | the one table of size ceilings, ARCH by PROFILE |
| `user/` | ring-3 programs: `dispatcher.c`, `consoled.c`, `kbdd.c`, `atad.c`, `ramblk.c`, `fsd.c`, `sh.c` and the test programs; `user/libc/` is the mini libc, `user/qbox/` the multi-call utilities |
| `manifests/` | the tables of services: `release.mf`, `headless.mf` and the ones the tests use |
| `tests/` | host tests (`*_host_test.c`), the QEMU runners (`qemu_cmd.py`, `release_smoke.py`, `powercut.py`, `boot_test.py`, `hw_test.py`) |
| `tools/` | CRC tool, manifest compiler, USB writer, the document checkers, the benchmark table |
| `bench/` | `RESULTS.md` (the table) and `baseline.json` (what a regression is measured against) |
| `docs/` | `ARCHITECTURE-LOG.md`: the history of tasks 1-35; `DEMO.md`: the demo scenario |
| `demo/` | `demo.ref`: the reference of `make demo`, one scene per line |
| `Makefile`, `build_and_run.sh`, `run.bat`, `run_wsl1.bat` | build, run, and the Windows entry points |

Rules for a change, in short: code is 64-bit clean (`uintptr_t`, `size_t`, explicit widths); a change is closed by a test; the kernel stays under its ceiling and the image under the loader's limit; the pages of rules are checked against the code (`make test-arch-doc test-project-doc test-readme test-demo-doc test-links`).

## 8. If something goes wrong

- **`make` fails with a missing 32-bit header** - install `gcc-multilib`.
- **`./build_and_run.sh: bad interpreter` / code 126** - CRLF line endings; convert the script to LF.
- **No QEMU window under WSL** - WSLg is needed for `make run`; otherwise use `make run-headless` or `run_wsl1.bat`.
- **`make clean` says `disk.img: Permission denied`** - the file belongs to another user (often after a run as root); remove it with `sudo rm disk.img`.
- **`make test-aspace-host` is skipped** - WSL1 cannot run 32-bit host programs; WSL2 or a Linux host can.
- **The image is over the limit** (`image: OVER`) - the TEST image is at about 99.5 % of the loader's 524 288 bytes; a new in-kernel test has to be paid for (see `PROJECT.md` §5).
- **A QEMU test hangs** - it is killed after its timeout and counted as a failure; the serial lines it printed are shown.

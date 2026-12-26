# Description

This program runs my [RISC-V CPU emulator](https://github.com/atoomnetmarc/RISC-V-emulator) as a normal executable on your operating system. It can run test programs and boot Linux.

The platform devices (CLINT, 16550 UART, SYSCON, PLIC, virtio-blk, virtio-console, virtio-net, virtio-rng and goldfish RTC) come from the shared [RISC-V-emulator-Devices](https://github.com/atoomnetmarc/RISC-V-emulator-Devices) library. `RiscvEmulatorLoad` and `RiscvEmulatorStore` connect them to the emulator.

Two build systems are supported:

- [PlatformIO Native](README-platformio.md)
- [CMake](cmake/README-cmake.md) — compiler-matrix testing without PlatformIO

Both write the binaries to `binaries/<compiler-tag>/<isa>`, where RISC-V-emulator-ACT expects them.

## Linux boot

The Linux target is the Sv32 image in [`RISC-V-emulator-Linux`](../RISC-V-emulator-Linux): OpenSBI at `0x80000000`, U-Boot at `0x80400000` and the kernel on the disk. Build the DTB from `configs/linux-mmu.dts`:

```sh
dtc -I dts -O dtb -o linux-mmu.dtb configs/linux-mmu.dts
```

The emulator loads the DTB at the address given with `-b`. It passes the physical address of the DTB in `a1` and hart ID `0` in `a0`.

The DTS declares 64 MiB of RAM and these devices:

| Device | Address | PLIC source |
| :-- | --: | --: |
| SYSCON | `0x00100000` | |
| CLINT | `0x02000000` | |
| 16550 UART | `0x10000000` | 4 |
| virtio-blk | `0x10001000` | 1 |
| virtio-console | `0x10002000` | 2 |
| virtio-net | `0x10003000` | 3 |
| virtio-rng | `0x10004000` | 5 |
| goldfish RTC | `0x10005000` | 6 |

The kernel detects the ISA from `riscv,isa-base` and `riscv,isa-extensions` in the CPU node. The older `riscv,isa` string is also present.

## Multi-stage boot

Use these options to load the boot stages:

| Option | Result |
| :-- | :-- |
| `-l <address>,<file>` | Loads an image at a physical address. Repeat it for each stage. |
| `-b <address>,<file>` | Loads the DTB at the address and sets `a1`. |
| `-b <file>` | Loads the DTB at the top of RAM and sets `a1`. |
| `-e <address>` | Sets the start PC. The default is `0x80000000`. |
| `<file>` | Loads a binary at `0x80000000`. Optional. |

This example loads OpenSBI `fw_jump` at `0x80000000`, U-Boot at `0x80400000` and the DTB at `0x82200000`, where `FW_JUMP_FDT_OFFSET` points:

```sh
./binaries/gcc/RV32I-linux-mmu \
    -b 0x82200000,linux-mmu.dtb \
    -l 0x80000000,/path/to/opensbi/ilp32/generic/firmware/fw_jump.bin \
    -l 0x80400000,u-boot.bin
```

## Devices

- `-D <file>` attaches a disk image to virtio-blk.
- `-N <ifname>` attaches an existing TAP interface to virtio-net. The interface must already exist and be up. An idle TAP interface never blocks the emulator.
- virtio-rng fills guest entropy buffers from the host `getrandom()` call. No command-line option is needed.
- The goldfish RTC samples the host `CLOCK_REALTIME` at init and advances from `CLOCK_MONOTONIC`. Guest writes change the emulated clock only. No command-line option is needed.

## Idle behaviour

When the guest executes `WFI`, the emulator sleeps in `ppoll()`. It wakes up when the CLINT timer expires, or when there is input on stdin or the TAP interface.

The longest sleep is one second when a timer is set, and one millisecond without a timer. The short limit keeps the ACT timeout tests within their time.

## Statistics at stop

When the emulator stops, it prints these statistics:

| Output | Meaning |
| :-- | :-- |
| `real`, `user`, `sys` | Run time, in the format of the Linux `time` command |
| `idle` | Time spent sleeping in `ppoll()`, and its share of `real` |
| `WFI` | Number of waits, wake-up reasons and longest sleep |
| `Allocated` | RAM size and number of bytes loaded from files |
| `RAM pages touched` | Number of 4 KiB pages written by CPU stores and file loads. Virtio DMA writes are not counted. |

## Debugging

- `-v [<start>]` prints the instruction trace, optionally from instruction `<start>`.
- `-p <interval>` prints the PC every `<interval>` instructions.
- `-m <instructions>` stops after `<instructions>` instructions.
- `-t [<count>]` logs traps with the machine CSRs and key registers, optionally only the first `<count>` traps.
- `-r` dumps all integer registers and the machine CSRs at stop.
- `-d <address>,<length>` hexdumps `<length>` bytes of RAM from `<address>` at stop.
- `-s <address>` stops before the instruction at `<address>` and dumps the registers.
- `-w <address>[,<length>]` stops on the first load or store that overlaps the range and dumps the registers.
- `-S <prefix>` enables snapshots and writes `<prefix>.json` with the CPU, CSR and device state and `<prefix>.bin` with the 64 MiB guest RAM.
- `-R <prefix>` restores a snapshot written by Native or SimAVR with `-S` and continues from the saved instruction and PC.
- `-C` forwards Ctrl-C to the guest as byte `0x03` instead of terminating the host on SIGINT. Use it with MicroPython to raise `KeyboardInterrupt`; stop a guest that ignores the byte with `kill`.

## Snapshots

A snapshot stores the state of a running guest, so that you can continue it later.

1. Start the emulator with `-S <prefix>`.
2. Send `SIGUSR1` to the emulator process. It writes `<prefix>.json` and `<prefix>.bin` and keeps running. Without `-S`, `SIGUSR1` ends the emulator.
3. Start the emulator with `-R <prefix>` to continue from the snapshot. `simavr-host -R <prefix>` can load the same snapshot.

Use the same disk image as when the snapshot was written. The snapshot does not contain the disk, and it cannot restore a TAP connection.

The JSON file contains:

- a magic value, a format version and the ISA flags; these are checked when you restore
- the instruction count, the PC, all integer registers and the CSRs
- the trap and WFI state
- the registers of the CLINT, PLIC, UART, virtio devices and goldfish RTC

64-bit values are decimal strings, because many JSON parsers lose digits of large numbers. The emulator writes to temporary files and renames them when they are complete, so you never see a partial snapshot. After a restore, the CLINT and the RTC follow the host clock again.

## Verification

After any source change (also in the emulator repo), run both:

- `pio run` — PlatformIO build
- `python3 cmake/run-matrix.py --all` — full compiler matrix

The matrix catches compiler-specific warnings that a build with one compiler misses, such as `-Wsign-conversion` in clang.

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

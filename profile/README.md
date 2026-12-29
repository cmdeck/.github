# cmdeck

**cmdeck** (*Command Deck*) is a minimal, modular bare-metal operating system written in modern freestanding C++20.

Designed to run directly on real hardware and virtual machines (`x86_64` UEFI, `aarch64`, `riscv64`, `loongarch64`), it combines a compact microkernel, isolated hardware drivers, and a graphical desktop workspace.

---

## Why We Build It

The core goal (**killer feature**) of **cmdeck** is to **run full-featured desktop applications built on the [`keelcpp`](https://github.com/keelcpp) and [`guikit`](https://github.com/guikit) infrastructure directly on bare metal — without a traditional general-purpose OS in between**.

Modern desktop operating systems carry decades of legacy layers, background services, and millions of lines of code between an application and the hardware. **cmdeck** lets you develop and debug desktop software on a standard host machine, then run it directly atop a thin bare-metal layer with instant startup, minimal overhead, and predictable hardware access:

- **Direct control from bootloader to pixel** — a unified, self-contained C++20 stack with zero external OS dependencies, powered by the [`keelcpp`](https://github.com/keelcpp) core ecosystem, the [`guikit`](https://github.com/guikit) graphical framework, and the [`numkit`](https://github.com/numkit) computing environment.
- **From Live-USB to full disk installation** — built to evolve into a standalone system installed directly onto target storage. For safe testing on live everyday hardware during active development, it also boots from a dual-partition USB drive (`/boot` + `/data`) with block-level write protection on internal PC drives and fast over-the-network updates.
- **Strict architectural boundaries** — the microkernel embeds zero vendor drivers and communicates with hardware modules exclusively through the stable `CMDECK_ABI` binary interface.

---

## How It Works

Everything around the microkernel is organized into three module types:

- **`*.drv`** — dynamically loadable ELF64 hardware drivers with mandatory Ed25519 cryptographic signatures (`DRVSIG01`), per-page `W^X`, `RELRO`, and guard pages.
- **`*.app`** — isolated user-space executables (Ring-3 ELF64 PIE) communicating via syscalls and IPC.
- **`*.nk`** — application scripts and interactive panels written in [`numkit`](https://github.com/numkit) for rapid automation, numerical computing, and UI.

Two interactive workspaces are available side by side (`Ctrl+Alt+F1` / `Ctrl+Alt+F2`):
1. **`TTY2` — Command Deck**: an immediate-mode graphical desktop shell powered by [`guikit`](https://github.com/guikit) for launching applications, scripts, drivers, and inspecting system state.
2. **`TTY1` — Framebuffer Console**: a fast text console with a built-in command shell and live system logs.

An integrated JSON-RPC server on port `:7777` with LAN UDP discovery provides remote control and atomic over-the-air (OTA) updates.

---

## Repositories

| Repository | Purpose |
| :--- | :--- |
| [`cmdeck/kernel`](https://github.com/cmdeck/kernel) | Freestanding C++20 Ring-0 microkernel, `CMDECK_ABI`, signed `*.drv` and Ring-3 `*.app` loaders, VFS (`FAT32` / `exFAT`), and built-in `NetStack` |
| [`cmdeck/drivers`](https://github.com/cmdeck/drivers) | Built-in and loadable `*.drv` drivers: USB (`xHCI`, Mass Storage, HID, Audio, Ethernet), `NVMe` / `VMD` / `AHCI`, networking (`Intel`, `Realtek`, `VirtIO`), `I2C-HID` touchpads, displays & GPUs (`Intel Xe`, `AMD`, `VirtIO-GPU`, `RPi`, `Rockchip/Mali`), and `HD Audio` |
| [`cmdeck/sdk`](https://github.com/cmdeck/sdk) | Pure Ring-3 C++20 user-space SDK and CMake helpers (`cmdeck_add_app`) for building `*.app` executables |
| [`cmdeck/shell`](https://github.com/cmdeck/shell) | **Command Deck** graphical shell (`TTY2`), interactive text console (`TTY1`), and remote JSON-RPC / atomic OTA server (`:7777`) |
| [`cmdeck/apps`](https://github.com/cmdeck/apps) | First-party user-space `*.app` programs and `*.nk` scripts |
| [`cmdeck/bundle`](https://github.com/cmdeck/bundle) | Unified workspace, CMake superbuild, host test suite, and developer tools (`cmdeck_sign`, `cmdeck_mkusb`, `cmdeck_ctl`) |

---

## Getting Started

The main entry point for building the full system, running host tests, and producing bootable images is **[`cmdeck/bundle`](https://github.com/cmdeck/bundle)**:

- `cmdeck_sign` — signs and verifies `*.drv` driver modules (Ed25519);
- `cmdeck_mkusb` — builds bootable GPT disk images (`FAT32 ESP` + `exFAT CMDECK_DATA`);
- `cmdeck_ctl` — discovers devices over LAN, runs diagnostics, transfers files, and performs atomic OTA updates.

---

## License

All projects in this organization are released under the **BSD Zero Clause License (`0BSD`)**.

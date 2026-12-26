# gm-j2534-lab

A hands-on lab that takes a mechanic from zero command-line experience to compiling, registering, and testing a **32-bit Windows J2534 pass-through DLL** against a simulated **2015 GM (GMLAN / CAN)** ECM—entirely on one laptop with zero vehicle risk.

> **Safety Warning (2015 GM Vehicles):**  
> This lab runs against a **local software emulator** over virtual COM ports. Do **not** attempt to write or flash a live 2015 GM ECM until you have verified read-only diagnostics, a stable battery maintainer, and recovery procedures.

## Toolchain
* **OS:** Windows 10 or 11
* **Shell & Compiler:** [MSYS2](https://www.msys2.org/) using the **32-bit (`MINGW32`)** toolchain (`gcc`, `make`, `cmake`, `git`)
* **Virtual Bus:** `com0com` virtual COM port pair (`COM10` ↔ `COM11`)
* **Target Protocol:** ISO 15765-2 / GMLAN-style CAN framing (read-only simulation)

## Repository Layout
* [`docs/`](docs/) — Step-by-step lessons (`01` through `09` + troubleshooting)

## Quickstart Reading Order
1. [01 — MSYS2 & Command Line Basics](docs/01-msys2-cli-basics.md)
3. [02 — Git & GitHub Basics](docs/02-git-github-basics.md)
2. [03 — C Hello World: Compiling & Linking](docs/03-c-compile-and-link.md)
4. [04 — Using `make` and `cmake`](docs/04-make-and-cmake.md)
6. [05 — Serial & Virtual COM Ports](docs/05-serial-and-virtual-ports.md)
7. [06 — Building the 2015 GM ECM Emulator](docs/06-gm-ecm-emulator.md)
8. [07 — Building & Registering the J2534 DLL](docs/07-j2534-dll-setup.md)
5. [08 — Windows Linking & The J2534 Registry](docs/08-windows-linking-registry.md)
9. [09 — Linking Everything Together](docs/09-end-to-end-wiring.md)
10. [Troubleshooting](docs/troubleshooting.md)
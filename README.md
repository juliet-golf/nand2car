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
* [`src/hello/`](src/hello/) — Starter C compiling/linking exercise
* [`src/emulator/`](src/emulator/) — 2015 GM ECM emulator
* [`src/passthru-shim/`](src/passthru-shim/) — Minimal 32-bit J2534-1 DLL
* [`src/harness/`](src/harness/) — `LoadLibrary` test client
* [`registry/`](registry/) — Windows Registry template and helper script

## Quickstart Reading Order
1. [01 — MSYS2 & Command Line Basics](docs/01-msys2-cli-basics.md)
2. [02 — C Hello World: Compiling & Linking](03-c-compile-and-link.md)
3. [03 — Git & GitHub Basics](02-git-github-basics.md)
4. [04 — Using `make` and `cmake`](docs/04-make-and-cmake.md)
5. [05 — Windows Linking & The J2534 Registry](08-windows-linking-registry.md)
6. [06 — Serial & Virtual COM Ports](05-serial-and-virtual-ports.md)
7. [07 — Building the 2015 GM ECM Emulator](06-gm-ecm-emulator.md)
8. [08 — Building & Registering the J2534 DLL](07-j2534-dll-setup.md)
9. [09 — Linking Everything Together](docs/09-end-to-end-wiring.md)
10. [Troubleshooting](docs/troubleshooting.md)
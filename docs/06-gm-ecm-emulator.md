# 06 — Building the 2015 GM ECM Emulator

**Objective:** Compile a lightweight C program that acts like a read-only 2015 GM (CAN/GMLAN) ECM on `COM10`.

## Protocol Scope (2015 GM)
2015 GM vehicles use **500 kbps High-Speed GMLAN (CAN)** with **ISO 15765-2** framing:
* Diagnostic tester sends requests on arbitration ID **`0x7E0`**
* ECM replies on arbitration ID **`0x7E8`**
* Our emulator listens on `COM10` for simple framed commands (e.g., `7E0 ...`) and responds with safe, canned read-only data (such as a simulated VIN or engine RPM).

## Build the Emulator
From the repo root inside **MSYS2 MINGW32**:

```bash
cd src/emulator
gcc -Wall -O2 ecm_emulator.c -o ecm_emulator.exe

# Run the Emulator
./ecm_emulator.exe COM10
```


> Expected Output:
```bash
[ECM] Listening on \\.\COM10 (2015 GM read-only GMLAN stub)
```

Leave this terminal window open while you complete Lessons 07 and 08.
Check Yourself
 * What arbitration ID does the ECM reply on when addressed at 0x7E0?
 * Is the emulator currently reading from COM10 or COM11?

---

### `docs/08-j2534-dll-setup.md`


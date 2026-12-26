# 09 — Linking Everything Together

**Objective:** Run the full chain from a test client → Windows Registry → J2534 `.dll` → `COM11` → `COM10` → GM ECM Emulator.

## Build the Test Harness
In your second **MSYS2 MINGW32** terminal:

```bash
cd src/harness
gcc -Wall -O2 test_harness.c -o test_harness.exe
```
Run the End-to-End Smoke Test
 * Verify Terminal 1 is still running ./ecm_emulator.exe COM10.
 * In Terminal 2, run:

```bash
./test_harness.exe
```

Expected Flow:
 * test_harness.exe reads FunctionLibrary from the Registry.
 * Loads j2534_shim.dll via LoadLibrary.
 * Calls PassThruOpen (opens `\\.\COM11`).
 * Sends a simulated 0x7E0 request via PassThruWriteMsgs.
 * Emulator receives it on COM10 and replies on 0x7E8.
 * Harness prints the response via PassThruReadMsgs and calls PassThruClose.
 
# Next Step: Real Hardware Safety
Once you are comfortable with how the DLL, Registry, and CAN IDs interact on com0com, the only swap for a real adapter (such as a CANable or OpenPort) is pointing the DLL at the real adapter's driver/COM port—starting read-only on the vehicle.

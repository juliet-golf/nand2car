# 07 — Building & Registering the J2534 DLL

**Objective:** Compile the minimal 32-bit `J2534-1` pass-through `.dll` and register it in Windows.

## Build the 32-bit DLL
Open a **second** **MSYS2 MINGW32** terminal:

```bash
cd src/passthru-shim
gcc -shared -Wall -O2 j2534_shim.c -o j2534_shim.dll -Wl,--kill-at
```

 * -Wl,--kill-at ensures exported \_\_stdcall function names stay clean (e.g., PassThruOpen instead of PassThruOpen@4) so diagnostic tools can find them with GetProcAddress.

Verify the Exported Functions
```
objdump -p j2534_shim.dll | grep -i PassThru
```

Confirm you see:
 * PassThruOpen
 * PassThruClose
 * PassThruConnect
 * PassThruDisconnect
 * PassThruReadMsgs
 * PassThruWriteMsgs
 * PassThruIoctl

Check Yourself
 * Does objdump show clean PassThruOpen exports with no @number suffix?
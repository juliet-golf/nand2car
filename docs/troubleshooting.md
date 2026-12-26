# Troubleshooting

* **`LoadLibrary` returns Error 193 (`ERROR_BAD_EXE_FORMAT`):**  
  Architecture mismatch. Both the `.exe` harness and `j2534_shim.dll` must be built inside **`MSYS2 MINGW32`** (32-bit), not `UCRT64` or `MINGW64`.
* **`GetProcAddress` returns `NULL`:**  
  Check `objdump -p j2534_shim.dll`. If you see `PassThruOpen@4`, rebuild with `-Wl,--kill-at`.
* **`CreateFileA` fails to open `COM10` or `COM11`:**  
  Confirm the `\\.\` prefix is present, no other terminal holds the port open, and `com0com` shows both ports in Device Manager.
* **`com0com` driver blocked by Windows:**  
  Use a signed `com0com` release, or check Windows Driver Signature Enforcement / test-signing policy on your lab machine.
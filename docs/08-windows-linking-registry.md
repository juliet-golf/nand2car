# 08 — Windows Linking & The J2534 Registry

**Objective:** Understand how Windows finds `.dll` files and how GM diagnostic software discovers a J2534 driver.

## Static vs. Dynamic Linking
* **Static (`.a` / `.lib`):** Code is copied directly into your `.exe`. Bigger file, fewer runtime dependencies.
* **Dynamic (`.dll`):** Code lives in a separate `.dll` loaded at runtime. This is how **J2534** works so one diagnostic program can talk to dozens of adapters without recompiling.

## How Windows Loads a DLL
1. Calling program calls `LoadLibrary("my_j2534.dll")`.
2. Calling program looks up functions by exact name using `GetProcAddress(handle, "PassThruOpen")`.
3. Windows searches in this order:
   4. The `.exe`'s own folder
   5. System folders (`SysWOW64` for 32-bit DLLs on 64-bit Windows)
   6. Directories in your `PATH`

## The J2534 "Phonebook" (Windows Registry)
Diagnostic tools don't guess where your `.dll` lives. On 64-bit Windows, 32-bit J2534 drivers register under:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\PassThruSupport.04.04\<YourAdapterName>
```

Required string values inside that key:
 * Name — Display name shown in the diagnostic tool
 * FunctionLibrary — Full path to your 32-bit .dll (e.g., C:\gm-j2534-lab\build\my_j2534.dll)
 * Vendor — Your name / project name
 * CAN / ISO15765 — DWORD set to 1 if supported

## How to Register a J2534 DLL (3 Ways)

> Note: Do **not** use `regsvr32` on `j2534_shim.dll`. J2534 drivers use Registry entries, not COM self-registration.

### Option 1: PowerShell Helper Script (Recommended)
Run **PowerShell as Administrator** from the `gm-j2534-lab` root:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\registry\install-driver.ps1 -DllPath "C:\gm-j2534-lab\src\passthru-shim\j2534_shim.dll"
```

### Option 2: Command Line (`reg.exe`)

In an **Administrator Command Prompt**, create the key and values directly:
  

```cmd
reg add "HKLM\SOFTWARE\WOW6432Node\PassThruSupport.04.04\GM-J2534-Lab-Shim" /f
reg add "HKLM\SOFTWARE\WOW6432Node\PassThruSupport.04.04\GM-J2534-Lab-Shim" /v Name /t REG_SZ /d "GM-J2534-Lab-Shim" /f
reg add "HKLM\SOFTWARE\WOW6432Node\PassThruSupport.04.04\GM-J2534-Lab-Shim" /v Vendor /t REG_SZ /d "gm-j2534-lab" /f
reg add "HKLM\SOFTWARE\WOW6432Node\PassThruSupport.04.04\GM-J2534-Lab-Shim" /v FunctionLibrary /t REG_SZ /d "C:\gm-j2534-lab\src\passthru-shim\j2534_shim.dll" /f
reg add "HKLM\SOFTWARE\WOW6432Node\PassThruSupport.04.04\GM-J2534-Lab-Shim" /v CAN /t REG_DWORD /d 1 /f
reg add "HKLM\SOFTWARE\WOW6432Node\PassThruSupport.04.04\GM-J2534-Lab-Shim" /v ISO15765 /t REG_DWORD /d 1 /f
```

### Option 3: `.reg` File (Manual / Reviewable)

Save a `register-j2534.reg` file (double-escaped backslashes are required) and double-click it to import:
  

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\PassThruSupport.04.04\GM-J2534-Lab-Shim]
"Name"="GM-J2534-Lab-Shim"
"Vendor"="gm-j2534-lab"
"FunctionLibrary"="C:\\gm-j2534-lab\\src\\passthru-shim\\j2534_shim.dll"
"CAN"=dword:00000001
"ISO15765"=dword:00000001
```

## Verify Registration

Confirm the values exist and point to a real file:
  

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\WOW6432Node\PassThruSupport.04.04\GM-J2534-Lab-Shim"
```

Expected check: `FunctionLibrary` prints the exact path to your 32-bit `.dll`, and `Test-Path` on that path returns `True`.


Check Yourself
 * Why is WOW6432Node in the registry path on 64-bit Windows?
 * What two Win32 functions does a J2534 client use to load a driver DLL?
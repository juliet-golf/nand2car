
# 05 — Serial & Virtual COM Ports (`com0com`)

**Objective:** Understand what a virtual null-modem cable is, install **com0com**, create a `COM10` <-> `COM11` pair, and verify bytes flow between them before wiring up the emulator and J2534 DLL.

## What Is `com0com`? (The Shop Analogy)
If you had two physical diagnostic boxes on a workbench, you'd connect them with a **null-modem serial cable**—a cable where Box A's *transmit* wire goes to Box B's *receive* wire, and vice versa.

**`com0com` (Null-Modem Emulator)** is an open-source Windows driver that creates that exact cable in software:
* It adds **two fake COM ports** (for us, `COM10` and `COM11`) to Windows Device Manager.
* Anything a program writes to `COM10` instantly arrives on `COM11`.
* Anything written to `COM11` instantly arrives on `COM10`.
* No USB adapter, no OBD-II cable, and no real 2015 GM vehicle are needed.

```text
[ecm_emulator.exe]  <-->  COM10  <=== com0com virtual cable ===>  COM11  <-->  [j2534_shim.dll]
```

## Installing `com0com` on Windows 10 / 11

1. Download a **signed** `com0com` installer release (for example, `com0com` 3.0.0.0 signed builds from SourceForge).
    
    - _Why "signed"?_ Modern 64-bit Windows blocks unsigned kernel drivers by default. Using a signed release avoids messing with Windows Test Signing mode.
        
2. Run the installer as **Administrator**.
    
3. During setup, make sure **Setup for COM port pairs** (`setupg.exe`) is selected.
    
4. You can uncheck the default `CNCA0 <-> CNCB0` pair later—we'll explicitly name ours `COM10` and `COM11`.
    

> **Tip (Driver Blocked?):** If Windows refuses to load the driver, check that you grabbed a **signed** installer and that Core Isolation / Memory Integrity isn't blocking older kernel drivers. On a dedicated lab machine, you can temporarily disable Memory Integrity in _Windows Security -> Device Security -> Core isolation_.
>   

## Creating the `COM10` <-> `COM11` Pair

1. Open the Start Menu and launch **Setup** under the `com0com` folder (**Run as Administrator**).
    
2. Click **Add Pair** (or select the existing default pair).
    
3. In the left box, change the port name to **`COM10`**.
    
4. In the right box, change the port name to **`COM11`**.
    
5. Check **use Ports class** on both sides (this makes them show up normally in Device Manager under `Ports (COM & LPT)`).
    
6. Click **Apply**.
    

## Verify It Worked (Before Running Any C Code)

1. Press `Win + X` -> **Device Manager**.
    
2. Expand **Ports (COM & LPT)**.
    
3. Confirm you see **both** `com0com - serial port emulator (COM10)` and `com0com - serial port emulator (COM11)` with no yellow warning triangles.
    

_(Optional sanity test)_: Open two **MSYS2 MINGW32** terminals and run:

> Terminal 1 (wait for incoming text on COM10)
```bash
cat /dev/ttyS9
```

> Terminal 2 (send text into COM11)
```bash
echo "7E0 02 01 0C" > /dev/ttyS10
```

_(In MSYS2, Windows_ _`COM10`_ _maps to_ _`/dev/ttyS9`_ _and_ _`COM11`_ _maps to_ _`/dev/ttyS10`_ _because numbering starts at 0.)_
If `7E0 02 01 0C` shows up in Terminal 1, your virtual cable is live.
  

## How Win32 Opens a COM Port in C

In Windows, port names `COM1` through `COM9` work by name, **but** **`COM10`** **and higher require the** **`\\.\`** **device prefix**:
  

```c
HANDLE hSerial = CreateFileA(
    "\\\\.\\COM10",                // Double backslashes because \ is an escape char in C
    GENERIC_READ | GENERIC_WRITE,   // Read and write access
    0,                              // Exclusive access (no sharing)
    NULL,                           // Default security
    OPEN_EXISTING,                  // Port must already exist
    0,                              // Synchronous (blocking) I/O
    NULL
);
```

Once opened, standard `ReadFile()` and `WriteFile()` pass raw bytes straight across the virtual cable between `COM10` and `COM11`.

## Check Yourself

- In plain terms, what hardware does `com0com` replace?
    
- Why do we pass `"\\\\.\\COM10"` instead of `"COM10"` to `CreateFileA()`?
    
- Which port does `ecm_emulator.exe` listen on, and which port does `j2534_shim.dll` open?
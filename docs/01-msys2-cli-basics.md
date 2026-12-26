# 01 — MSYS2 & Command Line Basics

**Objective:** Install MSYS2, launch the **32-bit (`MINGW32`)** shell, and navigate folders from the command line.

## Why `MINGW32` Instead of PowerShell or CMD?
SAE J2534 pass-through DLLs on Windows are traditionally **32-bit**. Using the MSYS2 `MINGW32` shell gives you standard Unix-style tools (`gcc`, `make`, `cmake`, `git`) that automatically target 32-bit Windows binaries.

## Prerequisites
* Windows 10 or 11
* Admin rights to install MSYS2

## Setup Commands
1. Download and install [MSYS2](https://www.msys2.org/) to the default path (`C:\msys64`).
2. Open **MSYS2 MINGW32** from the Start Menu (look for the blue/gray `MINGW32` icon—not `MSYS` or `UCRT64`).
    - Note: If it is missing from the Start Menu open it with File Explorer in `C:\msys64`.
3. Update packages and install the 32-bit toolchain:

```bash
pacman -Syu
pacman -S --needed nano mingw-w64-i686-gcc mingw-w64-i686-binutils mingw-w64-i686-cmake make git
```

 * Confirm your architecture and compiler:
```bash
echo $MSYSTEM
# echo $MSYSTEM prints `MINGW32`
gcc --version
# gcc --version prints a gcc.exe version string targeting i686-w64-mingw32
```

## Paths & Directory Trees
On disk, raw data isn't laid out neatly in one spot—operating systems put a directory tree over it so humans can find things. Think of folders as nested labels, with `/` at the very top as the **root**. A **path** is the chain of labels leading to a file or directory (for example, `/path/to/file.txt`).

There are two kinds of paths:
* **Absolute paths** start at `/` and spell out the full route from the root.
* **Relative paths** start from where you're standing—your **current working directory (`cwd`)**. Use `.` for the current directory and `..` for the parent directory above it. `./dest/` points to `dest/` inside `cwd`, `../dest/` steps up one level first, and `dest/` is shorthand for `./dest/`. You can mix them anywhere in a path—for example, `/path/./to/../to/file.txt` resolves to `/path/to/file.txt`.

## Everyday Navigation Commands

```bash
pwd                              # Print working directory (where you are)
ls -la                           # List files (including hidden ones)
mkdir -p /path/to/folder         # Create a folder (and any missing parents)
cd /path/to/folder               # Move into that folder
cd /c/                           # Access your Windows C:\ drive
cp file.c backup.c               # Copy a file
cp -r dest1/ dest2/              # Copy a directory and its contents
mv original_name.c new_name.c    # Move or rename a file or directory
ln target.c hardlink.c           # Create a hard link (same underlying file entry)
ln -s /path/to/target link_name  # Create a symbolic (soft) link to a path
rm backup.c                      # Delete a file (permanent—no Recycle Bin!)
```

​Note: `cp` and `mv` do very different work under the hood. cp duplicates the data into a new copy on disk, while mv just relabels the path and/or filename. `ln` adds another name pointing to the same underlying file (same filesystem). If `ln target.c hardlink.c` is run, one or the other can be deleted without removing the data from the disk. `ln -s` creates a shortcut-style pointer to a path—handy when wiring build trees or DLL folders without copying files. If the original name is deleted the data is removed and the link now points to nothing. 

## Editing Files
Once you can navigate to a file, you need a way to edit it. For quick changes right inside the terminal, use **`nano`**—it's a simple text editor that works like a stripped-down Notepad and shows its shortcuts right at the bottom of the screen.

If `nano` isn't installed yet, grab it with:

```bash
pacman -S nano
```

To open an existing file (or create a brand-new one):

```bash
nano notes.txt
```

Type normally to edit, then use these shortcuts (`^` means hold `Ctrl`):
* **`Ctrl + O`**, then **`Enter`** — Save the file (*Write Out*)
* **`Ctrl + X`** — Exit `nano` (if you have unsaved changes, press **`Y`** to save, then **`Enter`**)
* **`Ctrl + W`** — Search for text (*Where Is*)

> **Prefer a normal window?** You can always open a file in Windows Notepad straight from MSYS2:
> ```bash
> notepad.exe notes.txt
> ```
> Or if you have [VS Code](https://code.visualstudio.com/) installed, `code notes.txt` works too. Just make sure you save as plain text—don't use Word or WordPad, since they add hidden formatting that breaks C compilers.


Check Yourself
 * Does echo $MSYSTEM output MINGW32?
 * Can you cd /c/Users and run ls to see your Windows user folder?

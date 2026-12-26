# 04 — Using `make` and `cmake`

**Objective:** Build existing C projects—starting with `nand-car-src/hello/`—using `cmake`, `make`, and `./configure` without writing build scripts from scratch.

## How the Tools Fit Together
* **`CMakeLists.txt`:** A recipe file that tells `cmake` what targets to build (for example, `hello.exe` from `nand-car-src/hello/src/main.c` and `src/hello.c`).
* **`cmake`:** A generator. It reads `CMakeLists.txt` and creates the build files (`Makefile`s) for your environment—here, 32-bit **MSYS2 MINGW32**.
* **`make`:** Reads a `Makefile` and runs `gcc` only on files that changed.
* **`./configure`:** The older autotools equivalent of `cmake`—it probes your system and generates a `Makefile` before you run `make`.

## Building `hello` with `CMakeLists.txt`
In `nand-car-src`, the example lives at the root-level `hello/` directory with its C files under `src/` (and optional headers under `include/`):

```text
nand-car-src/hello/
├── CMakeLists.txt
├── include/          # Optional: if hello.h lives here instead of src/
└── src/
    ├── main.c
    ├── hello.c
    └── hello.h
```

Always build **out-of-source** inside a `build/` folder so you can wipe it cleanly if anything goes wrong:

```bash
cd nand-car-src/hello # If not already there.
cmake -S . -B build -G "Unix Makefiles"
cmake --build build
./build/hello.exe
```

* `-S .` points to `hello/`, where `CMakeLists.txt` lives.
* `-B build` puts generated Makefiles and compiled objects in `hello/build/` instead of cluttering `src/` or `hello/`.
* `-G "MinGW Makefiles"` forces `cmake` to target `mingw32-make` / `gcc` rather than Visual Studio.

## Running `make` Directly (and `./configure` Projects)
If a subproject already has a plain `Makefile`:

```bash
make
make clean        # Remove compiled outputs
```

If an older open-source or autotools repo includes a `configure` script (run inside MSYS2):

```bash
./configure --host=i686-w64-mingw32
make
```

## Reading Common Build Errors

| Error | Likely Cause | Fix |
|---|---|---|
| `CMake Error: could not find CMAKE_C_COMPILER` | Missing `MINGW32` `gcc` package | Run `pacman -S --needed mingw-w64-i686-gcc mingw-w64-i686-make` |
| `command not found: make` | `make` not installed or wrong shell | Open **MSYS2 MINGW32** and install `mingw-w64-i686-make` |
| `fatal error: foo.h: No such file` | Missing dev headers or library | Install the matching `mingw-w64-i686-*` package |
| `skipping incompatible libfoo.a` | 64-bit artifact mixed with 32-bit build | Delete `build/` (`rm -rf build`) and re-run in `MINGW32` |

## Check Yourself
* Which `cmake` flags separate `hello/src/` and `hello/CMakeLists.txt` from generated build artifacts?
* How do you wipe a broken CMake build for `hello` and start fresh? (`rm -rf build`)
```
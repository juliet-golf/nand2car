# 03 — C Compilation, Headers, and Shared Libraries

**Objective:** Build a working `main()` program, extract a `hello()` function, split it into a header/source pair, and compile a shared library linked from your main program.

## Step 1: Start With a Single `main.c`
`cd` into nand-car-src/hello/src. Open `main.c` (using `nano`, `notepad.exe`, or your editor) and start with the simplest possible program:

```c
#include <stdio.h>

int main(void) {
	printf("Hello world!\n");
	return 0;
}
```

Compile and run it in **MSYS2 MINGW32**:
  
```bash
gcc main.c -o hello.exe
./hello.exe
```

## Step 2: Pull the Print Logic Into `hello()`

Extract the `printf` call into its own function in the same file:
  
```c
#include <stdio.h>

void hello(void) {
	printf("Hello world!\n");
}

int main(void) {
	hello();
	return 0;
}
```

Re-compile and verify the behavior stays identical:
```bash
gcc main.c -o hello.exe
./hello.exe
```

## Step 3: Split Into `hello.c`, `hello.h`, and `main.c`

Now separate the implementation from the caller so other files can reuse `hello()`.
`hello/src/hello.h` (the contract / declaration):
```c
#ifndef HELLO_H
#define HELLO_H

void hello(void);

#endif
```

`nand-car-src/hello/src/hello.c` (the implementation):
```c
#include <stdio.h>
#include "hello.h"

void hello(void) {
	printf("Hello world!\n");
}
```

`main.c` (the caller, using quotes for a local include):
  

```c
#include "hello.h"

int main(void) {
	hello();
	return 0;
}
```

> **Note:** Spinning up a separate `.c` file and `.h` header just to print a static string is way overkill for a one-off script. You do it here to practice the plumbing—and later in the lab, because a J2534 pass-through DLL has to expose fixed function signatures that external diagnostic tools can load.

## Step 4: Compile a Shared Library (`.dll`)

In **MSYS2 MINGW32** on Windows, a shared-library is called a `.dll` (we'll cover Windows export/import macros and `LoadLibrary` in detail later):

```bash
gcc -shared hello.c -o hello.dll
gcc main.c -L. -lhello -o hello.exe
./hello.exe
```

- `-I` (when your header lives in another folder, like `-I../include`) tells `gcc` where to look for `"hello.h"`.
- `-L.` tells the linker to search the current directory for libraries.
- `-lhello` links against the matching library (`libhello.so` / `hello.dll` / import lib).
- On Windows, `hello.exe` also needs `hello.dll` reachable via `PATH` or sitting next to the `.exe` at runtime.


## Check Yourself
- Why does `main.c` use `#include "hello.h"` instead of `#include <stdio.h>`?
- If you change the text inside `hello()`, do you need to edit `main.c`?
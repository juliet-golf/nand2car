# 03 — C Hello World: Compiling & Linking

**Objective:** Understand the difference between **compiling** (source to object code) and **linking** (object code to `.exe` or `.dll`).

You don't need to memorize C syntax for this lab—just the two-stage pipeline every C/C++ automotive tool uses.

## Create the Starter File
In `nand-car-src/src/hello/hello.c`:

```c
#include <stdio.h>

int main(void) {
    printf("Hello from 32-bit MinGW!\n");
    return 0;
}
```

```bash
# Step 1: Compile Only (.c → .o)
cd src/hello
gcc -c hello.c -o hello.o
```
 * -c stops after compiling and assembling but does not link to any external dependencies.
 * The output hello.o is machine code, but it cannot run yet because calls like printf haven't been attached to Windows' standard C library.

```bash
# Step 2: Link into an Executable (.o → .exe)
gcc hello.o -o hello.exe
./hello.exe
```

```bash
# Expected Output:
Hello from 32-bit MinGW!
```

#TODO make a better dll 

Bonus: Building a Shared Library (.dll)
J2534 drivers aren't .exe files—they're .dll files loaded by another program. The only change is -shared:
gcc -shared -o example.dll hello.o

Check Yourself
 * What file extension does compiling with -c produce?
 * What happens if you try to run ./hello.o directly?


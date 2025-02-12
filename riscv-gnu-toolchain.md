[Libreries](Libreries)
## glibc
1. **Primary Audience**: General-purpose systems (i.e., desktop and server environments).
1. **Supported Platforms**: Typically used on x86, x86_64, ARM, PowerPC, and other systems with a rich operating system (e.g., Linux).
1. **Use Case**: Glibc is the default C library used in Linux distributions and many Unix-like systems. It is designed for systems with full-fledged operating systems, virtual memory, multitasking, and access to hardware floating-point support (FPUs).
1. **Features:**
* Comprehensive support for _multithreading, POSIX standards_, and many other features like _file I/O, networking_, and more.
* Full support for _floating-point_ operations when hardware FPUs are available.
* Optimized for systems with _virtual memory and complex OS features_.

## Newlib
1. **Primary Audience**: Embedded systems and bare-metal systems (i.e., systems without an operating system, or where resources are constrained).
1. **Supported Platforms:** Embedded architectures like RISC-V, ARM, MIPS, and PowerPC for systems without an OS or with a minimal OS (like RTOS).
1. **Use Case:** Newlib is designed for embedded systems and bare-metal environments. It is lightweight and provides basic C library functions that work in environments where full OS support (such as memory management, processes, and threads) isn't available.
1. **Features:**
* Offers a subset of standard library functions (like printf, malloc, memcpy, math.h, etc.).
* No OS dependencies. Newlib works in bare-metal environments (like microcontrollers) without requiring an OS.
* Implements software floating-point operations if the system lacks an FPU (floating-point unit).
* Supports custom hardware-specific optimizations for embedded systems.

## libgcc
1. **Purpose:** libgcc (GNU Compiler Collection runtime library) is primarily a low-level runtime library that provides compiler support routines for operations that are difficult or impossible to handle directly with assembly instructions.
1. **Key Functions:**
* Provides support for various compiler-generated operations, including exception handling, stack unwinding, integer division, and more.
* Implements low-level runtime functionality such as built-in functions (like __builtin_clz, __builtin_popcount), floating-point emulation (for systems without hardware FPU), and atomic operations.
* Handles operations related to stack frames, function calls, and register saving/restoring

> Note: GCC provides a low-level runtime library, @file{libgcc.a} or
@file{libgcc_s.so.1} on some platforms.  GCC generates calls to
routines in this library automatically, whenever it needs to perform
some operation that is too complicated to emit inline code for.
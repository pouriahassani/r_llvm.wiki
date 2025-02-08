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
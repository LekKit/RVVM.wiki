## Welcome to the RVVM wiki!

**RVVM** is a virtual machine / emulator for RISC-V guests, which emphasizes on performance, security, lean code and portability. It already runs a lot of guest operating systems, including Linux, Haiku, FreeBSD, OpenBSD, etc.
It also aims to run RISC-V applications on a foreign-arch host without full OS guest & isolation (Userland emulation).

RVVM supports most host operating systems, including Linux, *BSD, Mac OS, Windows, Haiku. It works pretty much on any POSIX/Win32 host. It even works in [WASM](https://lekkit.github.io/test/index.html), albeit slowly due to lack of JIT, and on DOS (via [HX Extender](https://www.japheth.de/HX.html))

## Performance

Emulation performance is usually higher than that of QEMU TCG, thanks to a tracing RVJIT with better IR decisions and less guest instructions splitting. RVJIT supports x86_64, ARM64 backends, as well as a reference RISCV64 backend. Hosts without a JIT backend are using a slower, albeit still pretty optimized and portable interpreter.

Support for KVM on real RISC-V hardware is planned, but requires a board with Hypervisor extension for this development. In the meantime, a special kernel module is being developed to match native speeds without a Hypervisor-capable hardware: https://github.com/LekKit/shadow_pgt. It already allows to reach native execution speed on a VisionFive 2 in many benchmarks, but a lot of work still has to be done. This kernel module should also allow speeding up guests on foreign-architecture hosts.

## Security

To prevent theoretical VM escape vulnerabilities from being exploited, kernel-level isolation is implemented via means of seccomp on Linux and pledge() on OpenBSD. Additionally, any capabilities are dropped and the process switches into user `nobody`, on any POSIX OS. In future, more means of isolation can be implemented for Windows and other *BSD hosts.

Other means of enhancing security include strict codestyle & compiler warning policies, extensive static analysis and use of sanitizers. Most codebase infrastructure is fuzzed locally.
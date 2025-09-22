## Get binaries from CI

Staging branch is continuously built in GitHub CI for Linux x86_64/arm64/riscv64/i386, Windows x86_64/arm64/i386, MacOS x86_64/arm64, FreeBSD x86_64, OpenBSD x86_64.

[![Artifacts](https://img.shields.io/badge/BIN-Artifacts-orange?style=for-the-badge)](https://nightly.link/LekKit/RVVM/workflows/build/staging) 
[![Release](https://img.shields.io/badge/BIN-Release-green?style=for-the-badge)](https://github.com/LekKit/RVVM/releases) 

## Installing package for your distribution

Officially maintained AUR package exists (Staging `rvvm-git`). 

[![AUR](https://img.shields.io/badge/Arch%20Linux-AUR-blue?style=for-the-badge&logo=archlinux)](https://aur.archlinux.org/packages/rvvm-git) 

## Installing build dependencies

### Debian based (Ubuntu, Mint, etc)
```sh
sudo apt install git build-essential libx11-dev libxext-dev libwayland-dev libxkbcommon-dev
```

### Arch
```sh
sudo apt pacman -S git base-devel libx11 libxext wayland libxkbcommon
```

### MacOS
Obtain [SDL2 dmg installer](https://github.com/libsdl-org/SDL/releases/download/release-2.32.10/SDL2-2.32.10.dmg), or install using your package manager
```sh
sudo brew install sdl2 || sudo port install libsdl2
```

## Building RVVM

```sh
git clone https://github.com/LekKit/RVVM
cd RVVM
make
cd release.linux.x86_64
./rvvm_x86_64 -h
```

Build process requires `make`, `git` and either `gcc` or `clang`.

Additionally, `libx11-dev` or `libsdl2-dev` will be needed for the respective GUI backends to be built.

### Building on Windows

The same steps may be replicated using a MinGW build environment, such as [w64devkit](https://github.com/skeeto/w64devkit/releases).

### Cross-compilation

To cross-compile RVVM for a different host arch / os, simply pass the C cross-compiler executable as `CC` variable:

```sh
make CC="x86_64-w64-mingw32-gcc"

make CC="zig cc -target aarch64-macos"

make CC="riscv64-linux-gnu-gcc"

make CC="x86_64-unknown-redox"
```

### Explaining useflags

The build system supports disabling/enabling features via useflags (For debugging, binary size reduction). Invoke `make help` target to show available useflags and targets. 

![image](https://github.com/user-attachments/assets/eef9dc3d-786c-4255-9909-3ff9928d87bd)

List of useflags with their default values:
```sh
# Debugging
USE_DEBUG=0          # Build optimized release with debug symbols
USE_DEBUG_FULL=0     # Build unoptimized -Og full debug build, not for production use!
USE_SPINLOCK_DEBUG=1 # Enable deadlock debugging (Minimal runtime overhead, recommended for production)

# CPU features
USE_RV32=1 # Enable riscv32 CPU support
USE_RV64=1 # Enable riscv64 CPU support
USE_FPU=1  # Enable floating-point (F/D) CPU extensions

# Infrastructure
USE_LIB=1 # Enable installing a shared librvvm library
USE_JNI=1 # Include native JNI bindings in shared librvvm (~1kb size overhead)
USE_LIB_STATIC=0 # Enable installing a static librvvm library
USE_ISOLATION=1  # Enable seccomp/pledge process isolation

# Acceleration/accessibility
USE_JIT=1 # Enable RVJIT accelerator (Ignored on unsupported host arches) 
USE_GUI=1 # Enable GUI VM window (Graphical display & input)
USE_NET=1 # Enable unprivileged userland networking stack

USE_SDL=2 # Enable SDL1/SDL2 GUI backend based on the 1/2 value - enabled by default on MacOS, Serenity
USE_X11=1 # Enable X11 GUI backend - enabled by default on Linux, *BSD, Solaris
USE_WIN32_GUI=1 # Enable Win32 GUI backend - enabled by default on Windows
USE_HAIKU_GUI=1 # Enable Haiku GUI backend - enabled by default on Haiku

# Devices
USE_FDT=1  # Enable automatic FDT generation, dtb file has to be manually passed otherwise
USE_PCI=1  # Enable PCI support in ATA, etc devices
USE_VFIO=1 # Enable VFIO PCI passthrough feature on Linux host
```

Example:
```sh
make USE_NET=0 USE_SDL=2 USE_VFIO=0 USE_LIB_STATIC=1 all lib
```

## Building RVVM using CMake

For some developers and environments it might be more convenient to use CMake:
```
git clone https://github.com/LekKit/RVVM
cd RVVM
cmake -S. -Bbuild
cmake --build build --target all
cd build
./rvvm -h
```

CMake build system supports same useflags as Make.

It is also possible to build on Windows using CMake + MSVC, but it's recommended to use GCC/Clang toolchains due to better optimizations and coverage.
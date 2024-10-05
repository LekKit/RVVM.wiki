## Get binaries from CI

Staging branch is continuously built in GitHub CI for Linux x86_64, Windows x86_64 and MacOS x86_64.

You may obtain nightly CI build here: https://nightly.link/LekKit/RVVM/workflows/build/staging

## Building RVVM using GNU Make (Recommended)

Basic usage (Building a standalone VM binary):
```sh
git clone https://github.com/LekKit/RVVM
cd RVVM
make
cd release.linux.x86_64
./rvvm_x86_64 -h
```

Build process requires `make`, `git` and either `gcc` or `clang`.

Additionally, `libx11-dev` or `libsdl2-dev` will be needed for the respective GUI backends to be built.

The build system supports disabling/enabling features via useflags. Invoke `make help` target to show available useflags and targets. 

![image](https://github.com/user-attachments/assets/eef9dc3d-786c-4255-9909-3ff9928d87bd)

### Building on Windows

The same steps may be replicated using a MinGW build environment, such as [w64devkit](https://github.com/skeeto/w64devkit/releases).

### Cross-compilation

To cross-compile RVVM for a different host architecture / operating system, simply pass the C compiler executable as `CC` variable.

Sometimes passing the `OS` varible may be needed if cross-compiling to an OS the build system doesn't recognize yet.

Examples:
```sh
make CC=x86_64-w64-mingw32-gcc
```
```sh
make CC="zig cc -target aarch64-macos"
```
```
make CC=riscv64-linux-gnu-gcc
```
```sh
make CC=x86_64-unknown-redox OS=Redox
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

It is also possible to build on Windows using CMake + MSVC, but compiling with MSVC should be avoided if possible due to worse compiler opimizations.
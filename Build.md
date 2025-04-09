# Build Instructions

## Prerequisites
* CMake
* Git
* Ninja
* C++ Toolchain (Visual Studio/Xcode/...)
* Rust Toolchain (pass `-DMOMO_ENABLE_RUST_CODE=0` to cmake to disable requirement)

## Getting Started

Clone the repository with submodules:
```bash
git clone https://github.com/momo5502/emulator.git
cd emulator
git submodule update --init --recursive
```

## Visual Studio 2022 (Windows)

Run the following commands in an x64 Development Command Prompt:

```bash
cmake --preset=vs2022
```

Solution will be generated at `build/vs2022/emulator.sln`

## Ninja (Linux, macOS, ...)

Debug build:

```bash
cmake --workflow --preset=debug
```

Release build:

```bash
cmake --workflow --preset=release
```

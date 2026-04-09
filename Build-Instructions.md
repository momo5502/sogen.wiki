# Build Instructions

## Prerequisites

### Native build

- CMake 3.26 or newer
- Git
- Ninja for the `debug` and `release` workflow presets
- A C++ toolchain (Visual Studio, Clang, GCC, Xcode, ...)
- Rust, unless you configure CMake with `-DMOMO_ENABLE_RUST_CODE=0`

### Web frontend

- Node.js
- npm

## Clone the repository

Clone with submodules so the native dependencies are available:

```bash
git clone --recurse-submodules https://github.com/momo5502/sogen.git
```

## Native builds

### Visual Studio 2022 (Windows)

Run the configure step from an x64 Developer Command Prompt:

```bash
cmake --preset=vs2022
```

This generates the Visual Studio project files under `build/vs2022/`. From there you can either open the generated solution in Visual Studio or build with CMake.

### Ninja workflows (Linux, macOS, Windows)

Debug build:

```bash
cmake --workflow --preset=debug
```

Release build:

```bash
cmake --workflow --preset=release
```

These presets configure and build into `build/debug/` or `build/release/` respectively.

## Standalone tools

The native source tree always includes the core libraries. When standalone tools are enabled, the build also includes targets such as:

- `analyzer`
- `debugger`
- `fuzzing-engine`
- `fuzzer`
- `windows-emulator-test`

On 64-bit Windows builds, the repository also adds Windows-only tools and sample binaries.

## Web frontend (`page/`)

The browser frontend is built separately from the native code:

```bash
cd page
npm install
npm run dev
```

Useful scripts from `page/package.json`:

- `npm run dev` starts the Vite development server.
- `npm run build` creates a production build.
- `npm run preview` serves the production build locally.

See [Web Playground](./Web-Playground) for how the frontend behaves at runtime.
# Sogen Wiki

Sogen is a Windows user-space emulator with a native analyzer, multiple execution backends, and a browser playground.

This wiki focuses on the current codebase: how to build it, how to run the analyzer, how to use the web frontend, and how the major subsystems fit together.

## Getting Started

- [Build Instructions](./Build-Instructions)
- [Run The Emulator](./Run-The-Emulator)
- [Web Playground](./Web-Playground)
- [Run The Tests](./Run-The-Tests)

## Reference

- [Architecture](./Architecture)

## What lives in the repository?

- `src/` contains the native emulator, analyzer, tests, and supporting tools.
- `page/` contains the React/Vite web frontend used by `sogen.dev`.
- `deps/` contains vendored dependencies such as Unicorn, Capstone, FlatBuffers, and googletest.
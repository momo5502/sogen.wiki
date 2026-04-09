# Run The Tests

The project uses CTest, but the test setup is a little more involved than a normal unit-test-only project because the emulator needs sample binaries and an emulation root.

## What gets tested

The native test suite includes at least two important pieces:

- `windows-emulator-test`: the core emulator test binary built from `src/windows-emulator-test/`.
- `analyzer-test`: a Python-driven test in `src/analyzer/test.py` that runs the analyzer against a sample binary.

## Prerequisites

### 1. Build the code

Build the project for your host platform first. If your host platform is not Windows, also build the Windows artifacts because some tests depend on Windows sample binaries.

If you build Windows artifacts separately for a non-Windows host workflow, copy the needed files from the Windows `artifacts/` directory into the host build's `artifacts/` directory before running the tests.

### 2. Prepare an emulation root

Set up an emulation root as described in [Run The Emulator](./Run-The-Emulator#emulation-root-environment). In CI this is provided as `build/<preset>/artifacts/root`.

### 3. Provide the required environment variables

The tests expect these environment variables:

- `EMULATOR_ROOT`
  - Path to the emulation root directory.
- `ANALYSIS_SAMPLE`
  - Path to a sample binary used by the analyzer tests. CI uses `build/<preset>/artifacts/test-sample.exe`.
- `EMULATOR_ICICLE`
  - Set to `1` or `0` to choose the icicle or Unicorn backend for the test run.

On Windows you can also set `EMULATOR_WHP=1` for WHP-based runs when that backend is available.

## Running the suite

From a Ninja build directory:

```bash
cd build/release
ctest --verbose -j
```

You can substitute `build/debug` if you built the debug workflow preset instead.

### Visual Studio

Build the `RUN_TESTS` target, or run `ctest --verbose -j` from the generated build directory after building the binaries.

## Notes

- `windows-emulator-test` is run through `gtest-parallel` in the CMake test registration.
- `analyzer-test` is launched from the analyzer output directory and reads `EMULATOR_ROOT` and `ANALYSIS_SAMPLE` from the environment.
- CI smoke tests also run standalone analyzer invocations against `c:/test-sample.exe` inside the prepared root.
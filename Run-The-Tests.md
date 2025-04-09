# Prerequisites

Running the tests is not trivial, as it requires a special setup.

## 1. Build the Code
You must have built the code for Windows and your host platform.
See the [Build Instructions](./Build-Instructions) for more details.

Building for windows, if it's not your host platform, is required, as the tests need the samples to run.

Once you built everything, just copy all the windows files in the `artifacts` folder into the `artifacts` folder of your host platform.

## 2. Emulation Root Environment

You must have created an emulation root environment See [Emulation Root Environment](./Run-The-Emulator#emulation-root-environment) for more details.

## 3. Environment Variables

The tests need a few environment variables to work:

* `EMULATION_ROOT`
  * This should point to the folder of the emulation root environment:
* `EMULATION_SAMPLE`
  * Points to a sample binary that is used for the tests. The CI uses the dump-apiset.exe, so e.g.: `<...>/build/release/artifacts/dump-apiset.exe`
* `EMULATION_ICICLE`
  * This can be set to `1` or `0`, depending on whether the Icicle, or Unicorn emulation backend should be used for the tests

# Running Tests

The project uses CTest for testing. Choose your preferred method:

**Visual Studio:**
- Build the `RUN_TESTS` target

**Ninja:**
```bash
cd build/release  # or build/debug
ctest
```

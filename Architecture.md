# Architecture

Sogen is split into a backend layer, a Windows emulation core, and several frontends and tools around that core.

## Source tree at a glance

The native targets are assembled from `src/` in a few layers:

- Core libraries: `common`, `emulator`, `gdb-stub`, `windows-emulator`, `windows-gdb-stub`, `backend-selection`
- Backend implementations: `backends/unicorn-emulator`, `backends/icicle-emulator`, `backends/whp-emulator`
- Standalone tools and tests when enabled: `analyzer`, `debugger`, `fuzzing-engine`, `fuzzer`, `windows-emulator-test`
- Windows-only extras on 64-bit Windows builds: `tools/` and `samples/`

The repository also contains `page/`, which is a separate React/Vite frontend for the browser playground.

## Backends

The execution backend provides the x86-64 CPU implementation. The repository currently supports:

- [Unicorn Engine](https://github.com/unicorn-engine/unicorn)
- [icicle-emu](https://github.com/icicle-emu/icicle-emu)
- [Windows Hypervisor Platform (WHP)](https://learn.microsoft.com/en-us/virtualization/api/hypervisor-platform/hypervisor-platform) on supported 64-bit Windows builds

Runtime selection happens in `backend-selection`:

1. If `EMULATOR_WHP=1` is set on a supported build, use WHP.
2. Otherwise, if `EMULATOR_ICICLE=1` is set and Rust-backed code is available, use icicle.
3. Otherwise, fall back to Unicorn.

Current caveat: the icicle path does not support the WOW64 x64-to-x86 transition case yet.

## Windows emulation core

The central orchestrator is the `windows-emulator` target. At the public interface level it owns or coordinates:

- filesystem access
- memory management
- registry access
- Windows version data
- PE/module loading
- syscall dispatch
- thread scheduling
- snapshot save/restore and serialization
- callback surfaces for logging, memory events, instructions, syscalls, stdout, and I/O activity

A useful way to think about it is: the backend executes instructions, while `windows-emulator` makes those instructions feel like they are running inside a Windows process.

## Process state (`process_context`)

`process_context` is the per-process NT state container used by `windows-emulator`. It is responsible for setting up and tracking things such as:

- PEB and process parameters
- thread creation and the active thread
- WOW64-specific state when the executable requires it
- KnownDLL tables and API-set data
- handle/object stores for files, sections, devices, ports, registry keys, windows, timers, threads, and other kernel-style objects
- atom tables and window class state

That split matters because much of the Windows-facing behavior is not just syscall dispatch; it depends on preserving consistent process state over time.

## Frontends and tools

### Analyzer

The main supported frontend is `analyzer`. It is the operator-facing CLI used to run applications, resume snapshots, load minidumps, emit reports, and attach GDB-compatible debuggers.

### Browser playground

The browser frontend lives under `page/` and powers `sogen.dev`. It provides a sandboxed way to load a prepared filesystem, run binaries in the browser, inspect logs, and change common analyzer-style settings.

See [Web Playground](./Web-Playground) for details.

### Fuzzer

The repository still contains a `fuzzer` target, but it depends on snapshot stability and is not the primary documented workflow today.

## Testing

The native test targets are registered through CTest. The most important ones are `windows-emulator-test` for the core emulator behavior and `analyzer-test` for analyzer-driven flows. See [Run The Tests](./Run-The-Tests) for the environment setup they require.
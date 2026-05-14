# Run The Emulator

This page focuses on the `analyzer` frontend, which is the primary way to execute a program under Sogen.

## Run modes

The analyzer supports three input modes:

- Run an application directly.
- Resume from a snapshot with `-a` / `--snapshot`.
- Load a minidump with `--minidump`.

General form:

```bash
analyzer [options] [application] [args...]
```

## Emulation root environment

The emulation root is a folder containing the data the emulator needs when it cannot rely on the host Windows installation directly. It is usually required on non-Windows hosts.

### Structure

```text
root
├─ api-set.bin
├─ registry
│  ├─ NTUSER.DAT
│  ├─ SYSTEM
│  └─ ...
└─ filesys
   └─ c
      ├─ users
      └─ windows
         └─ system32
            ├─ ntdll.dll
            └─ ...
```

### What each part is for

- `api-set.bin`: API-set mapping data used to resolve `api-ms-*` DLL names.
- `registry/`: a registry snapshot used by the emulator.
- `filesys/`: the emulated filesystem. File and directory names should be lowercase.

### Create one

You can create an emulation root on Windows by running [`create-root.bat`](https://github.com/momo5502/sogen/blob/main/src/tools/create-root.bat) as administrator. After that, run `dump-apiset.exe` and copy the resulting `api-set.bin` into the `root` directory.

### Download one

If you do not want to create one yourself, download a prebuilt root artifact from the project's GitHub Actions artifacts or from here: https://sogen.dev/root.zip

## Running the analyzer

### On Windows without an emulation root

On Windows, the analyzer can use the host filesystem. The only required extra input is a registry dump placed next to `analyzer.exe`. You can create that dump with [`grab-registry.bat`](https://github.com/momo5502/sogen/blob/main/src/tools/grab-registry.bat).

```bash
analyzer path-to-your.exe program-argument-1 program-argument-2
```

### With an emulation root

When you use `-e`, place the target somewhere under `root/filesys/`. For example, `root/filesys/c/your.exe` becomes `c:/your.exe` inside the emulator.

```bash
analyzer -e path-to-your-root c:/your.exe program-argument-1 program-argument-2
```

### From a snapshot

```bash
analyzer -a snapshot.snap
```

### From a minidump

```bash
analyzer --minidump crash.dmp
```

## Backend selection

Runtime backend selection is driven by environment variables:

- Default: Unicorn.
- `EMULATOR_ICICLE=1`: use icicle when Rust-backed code is enabled in the build.
- `EMULATOR_WHP=1`: on supported 64-bit Windows builds, prefer the Windows Hypervisor Platform backend.

Selection precedence is: WHP first when available and enabled, then icicle when enabled, otherwise Unicorn.

Current caveat: the icicle backend does not support the WOW64 cross-architecture case yet, so x64-to-x86 transitions are not a supported way to run WOW64 programs there.

## Debugging

- `-d` / `--debug` enables GDB remote debugging mode.
- `--bind <ip>` changes the listen address in debug mode.
- `--port <port>` changes the listen port in debug mode.
- `--bind` and `--port` require `-d`.

## Common analyzer options

### Logging and output

| Option | Effect |
|--------|--------|
| `-s`, `--silent` | Only print the application's stdout. |
| `-v`, `--verbose` | Enable verbose logging. |
| `-c`, `--concise` | Suppress most logging until the application code runs. |
| `-b`, `--buffer` | Buffer stdout and flush it at the end. |
| `--report <path>` | Write machine-readable analysis events to a file. |
| `--report-format <format>` | Select the report format. The current implementation supports `jsonl`. |
| `-t`, `--tenet-trace` | Enable Tenet tracing output. |

### What to watch

| Option | Effect |
|--------|--------|
| `-m`, `--module <module>` | Track activity for one or more modules. |
| `-i`, `--ignore <funcs>` | Comma-separated list of functions to ignore. |
| `-x`, `--exec` | Log reads and writes to executable memory. |
| `-f`, `--foreign` | Log access to memory owned by other modules. |
| `-fx`, `--first-exec` | Print first executions of sections. |
| `-is`, `--inst-summary` | Print a summary of executed instructions for the analyzed modules. |
| `-ss`, `--skip-syscalls` | Skip logging of regular syscalls. |

### Inputs and environment

| Option | Effect |
|--------|--------|
| `-e`, `--emulation <path>` | Set the emulation root path. |
| `-a`, `--snapshot <path>` | Load a snapshot. |
| `--minidump <path>` | Load a minidump. |
| `-p`, `--path <src> <dst>` | Map a Windows path in the emulator to a host path. |
| `-r`, `--registry <path>` | Set the registry path when not using an emulation root. |
| `--env <var> <value>` | Inject an environment variable into the emulated process. |
| `-rep`, `--reproducible` | Stub clocks and similar mechanisms to make runs more reproducible. |

## Examples

```bash
analyzer -v -e path/to/root c:/test-sample.exe
analyzer --report run.jsonl -e path/to/root c:/test-sample.exe
analyzer -d --bind 127.0.0.1 --port 28960 -e path/to/root c:/test-sample.exe
analyzer -e path/to/root -p c:/analysis-sample.exe /host/path/sample.exe c:/analysis-sample.exe
```
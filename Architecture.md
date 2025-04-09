| :exclamation:  This page is still under construction   |
|--------------------------------------------------------|

# Backends

The backends provide the emulation of the x86-64 CPU Architecture.
There are two supported implementations:

* [Unicorn Engine](https://github.com/unicorn-engine/unicorn)
* [icicle-emu](https://github.com/icicle-emu/icicle-emu)

# Core

The core component is the `windows-emulator` target.

It combines different modules and performs various tasks:

* syscall emulation
* PE module mapping
* exception handling
* memory management
* threads
* registry
* I/O devices
* ...

# Frontend

Frontends use the emulator core to perform a certain task.
There are currently two frontends:
The `analyzer` target and the `fuzzer` target.

## Analyzer

The analyzer performs analysis on the given executable.
The idea is to have all analysis logic, such as printing interesting memory accesses, within this component.
At the moment, this is not the case yet. Much of the analysis logic is still part of the core, and has to be moved out sooner or later.

## Fuzzer

An attempt at writing a super basic fuzzer. However, due to parts of the snapshot mechanism being unstable, this is entirely broken and unused.
I hope to be able to revive it some day.

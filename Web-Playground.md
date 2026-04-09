# Web Playground

The repository contains a separate browser frontend under `page/`. It powers `sogen.dev` and exposes a browser-hosted way to run Sogen with a prepared filesystem, adjustable settings, and live execution status.

## Build and run locally

From the `page/` directory:

```bash
npm install
npm run dev
```

Other useful scripts:

- `npm run build` creates a production build.
- `npm run preview` serves the production build locally.

The frontend is built with React, TypeScript, Vite, and `vite-plugin-pwa`.

## Routes

The frontend defines three main routes:

- `#/` - landing page
- `#/playground` - the interactive emulator UI
- `#/emulate/:encodedData?` - accepts launch data, stores it, then redirects into the playground

The encoded launch data is base64-encoded JSON containing:

- `file`: the Windows path to launch inside the emulator
- `storage`: the URL used to download the binary into the virtual filesystem

## Filesystem bootstrap

On first use, the playground downloads `./root.zip`, extracts it, and stores it in an IndexedDB-backed filesystem.

Important behavior:

- The virtual filesystem is mounted under `/root` in the browser runtime.
- Windows paths inside the playground map to `/root/filesys/...`.
- If `/root/api-set.bin` already exists, the cached filesystem is reused instead of downloading `root.zip` again.
- Resetting the filesystem deletes the IndexedDB-backed storage and forces a fresh bootstrap on the next run.

## Typical workflow

1. Open the playground.
2. Click **Start** to initialize the filesystem and open the filesystem explorer.
3. Upload or download a target executable into the virtual filesystem.
4. Run the executable from its emulated Windows path.
5. Observe logs, execution time, active thread count, reserved/committed memory, and executed instruction count.
6. Pause, resume, stop, or export logs as needed.

The explorer supports:

- selecting `.exe` files to run
- drag-and-drop uploads
- creating folders
- renaming files and folders
- deleting files and folders
- downloading files back to the host
- resetting the entire filesystem

## Settings

The playground maps UI settings onto analyzer-style switches. The current UI exposes:

- logging mode: regular, verbose, concise, or silent
- stdout buffering
- executable-memory access logging
- foreign-module access logging
- instruction summary output
- filesystem persistence across runs
- optional 64-bit WebAssembly mode when the browser supports it
- command-line arguments
- ignored functions
- interesting modules

These settings are stored in browser local storage.

## Runtime model

The frontend talks to `emulator-worker.js` and tracks emulator state transitions such as:

- stopped
- paused
- running
- success
- failed

It can also issue pause, resume, stop, and state-query events while the worker reports back status metrics and the final application exit code.

## PWA and offline behavior

The frontend is configured as a Progressive Web App:

- it can register a service worker
- it supports installation prompts
- it automatically reloads when an updated service worker takes control

One important caveat: `root.zip` is explicitly excluded from the Workbox precache configuration. That means the application shell can be cached for offline use, but the initial emulation root still needs to be fetched separately unless it is already present in IndexedDB.

## Relation to the native analyzer

The browser playground is not a separate product with separate concepts. It exposes a subset of the same operational ideas as the native analyzer:

- prepared filesystem / emulation root
- analyzer-style switches for logging and filtering
- executable launch by emulated Windows path
- runtime status and debugger-style control

If you want the full CLI surface, snapshot/minidump flows, or GDB integration, use the native `analyzer` documented in [Run The Emulator](./Run-The-Emulator).

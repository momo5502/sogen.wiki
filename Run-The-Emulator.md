
# Emulation Root Environment

The emulation root environment is a folder that contains all the data necessary for the emulator to run.

It is usually only required on non-windows platforms.

## Structure

It looks like this:

```
root  
├─ api-set.bin  
├─ registry  
│ ├─ NTUSER.DAT  
│ ├─ SYSTEM  
│ ├─ ...  
├─ filesys
│ ├─ c  
│ │ ├─ users  
│ │ │ ├─ ...
│ │ ├─ windows  
│ │ │ ├─ system32   
│ │ │ │ ├─ ntdll.dll  
│ │ │ │ ├─ ... 
``` 

Here is a small description of the structure:
* api-set.bin
    * Some microsoft technicality, it contains a mapping of the api-ms-*.dlls to their real implementation
* filesys
    * Provides the filesystem to the emulator and contains all DLLs and files the emulator needs to access. Names should be all lowercase!
* registry
    * Provides a snapshot of the registry to the emulator

## Create One

It can be created by running the [create-root.bat](https://github.com/momo5502/sogen/blob/main/src/tools/create-root.bat) as administrator.

This will create a registry dump and copy most Windows DLLs into a folder called `root`.

After that, you still need to run the `dump-apiset.exe` that is built with the source and copy the `api-set.bin` into the `root` folder.

## Download One

The simplest way is to just grab one from the GitHub actions:  
Go to the [actions](https://github.com/momo5502/emulator/actions?query=branch%3Amain), select the latest one and download one of the artifacts with the name `Windows 20** Emulation Root`.

# Run The Analyzer

## Without Emulation Root Environment

If you want to run the analyzer without creating an emulation root environment, you can do so, on Windows.
It will use the host filesystem.

The only requirement is to place a registry dump next to the `analyzer.exe`.
It can be created by running the [grab-registry.bat](https://github.com/momo5502/sogen/blob/main/src/tools/grab-registry.bat) as administrator.

Once that's done, you can run the analyzer like this:

```bash
analyzer path-to-your.exe program-argument-1 program-argument-2
```

## With Emulation Root Environment

Running on any other platform than windows requires to specify the emulation environment with `-e`.  

You can then place `your.exe` somewhere within the filesystem folder in the emulation environment, e.g. `root/filesystem/c/your.exe`.

You can then run the analyzer like this:

```bash
analyzer -e path-to-your-emulation-root c:/your.exe program-argument-1 program-argument-2
```

## Choosing a backend

By default, Unicorn is used as emulation backend.  

However, icicle-emu can be enabled by setting the `EMULATOR_ICICLE=1` environment variable.  

On Windows, Hyper-V can also by used by setting the `EMULATOR_WHP=1` environment variable.


## Options

| Option                                 | Effect                                                                                       |
|----------------------------------------|----------------------------------------------------------------------------------------------|
| -d                                     | Wait for a GDB Debugger                                                                      |
| -s                                     | Don't print anything except the application's stdout                                         |
| -v                                     | Enable verbose logging                                                                       |
| -c                                     | Enable concise logging (recommended)                                                         |
| -b                                     | Buffer stdout. Forces the application to write to stdout all at once at the end              |
| -e C:\emulation-environment\root\      | Set emulation environment                                                                    |
| -m some_module.dll                     | Analyze and log activity for given module, can be specified mutliple times                   |
| -a snapshot.snap                       | Load and resume emulation from snapshot                                                      |
| -i FunctionToIgnore                    | Ignore given function in the anlysis process                                                 |
| -p C:\emulator\path.exe /host/path.exe | Map a specific file in the emulator onto a different path on the host filesystem             |
| -r C:\registry\path                    | Specify the path to a registry dump (Windows only, if the emulation environment is not used) |
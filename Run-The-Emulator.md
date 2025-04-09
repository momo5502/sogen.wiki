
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
├─ filesystem  
│ ├─ C  
│ │ ├─ Users  
│ │ │ ├─ EmulatorUsername  
│ │ │ │ ├─ ...  
│ │ ├─ Windows/  
│ │ │ ├─ System32/  
│ │ │ │ ├─ ntdll.dll  
│ │ │ │ ├─ ... 
``` 

Here is a small description of the structure:
* api-set.bin
    * Some microsoft technicality, it contains a mapping of the api-ms-*.dlls to their real implementation
* filesystem
    * Provides the filesystem to the emulator and contains all DLLs and files the emulator needs to access. Names should be all lowercase!
* registry
    * Provides a snapshot of the registry to the emulator

## Create One

It can be created by running the [create-root.bat](https://github.com/momo5502/emulator/blob/main/src/tools/create-root.bat) as administrator.

This will create a registry dump and copy most Windows DLLs into a folder called `root`.

After that, you still need to run the `dump-apiset.exe` that is built with the source and copy the `api-set.bin` into the `root` folder.

## Download One

The simplest way is to just grab one from the GitHub actions:  
Go to the [actions](https://github.com/momo5502/emulator/actions?query=branch%3Amain), select the latest one and download one of the artifacts with the name `Windows 20** Emulation Root`.

# Run The Analyzer

TODO
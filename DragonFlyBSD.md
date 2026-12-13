### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
6.4.2 (x64) | GCC 8.3.0 (x64)    | Compiled | Passed
6.4.2 (x64) | GCC 15.2.0 (x64)   | Compiled | Passed
6.4.2 (x64) | GCC 16.1.0 (x64)   | Compiled | Passed
6.4.2 (x64) | Clang 23.1.2 (x64) | Compiled | Passed

### Installation

_DragonFlyBSD_ can be downloaded from the official [page](https://www.dragonflybsd.org/download/). After installation it should be configured for package repository. More information about package management is available [here](https://www.dragonflybsd.org/docs/howtos/DPortsUsage/). Repository contains all required packages (_GCC_, _Clang_, _CMake_).

### QEMU

_DragonFlyBSD_ can be run in QEMU, see an example command below:
```
qemu-system-x86_64 -m 2048 -M pc -smp cpus=2,sockets=1,cores=2,threads=1 \
  -drive if=none,media=cdrom,id=cd_main,readonly=on \
  -device ide-cd,bus=ide.0,drive=cd_main,bootindex=0 \
  -drive if=none,media=disk,id=main_hdd,file=dragonflybsd.qcow2 \
  -device ide-hd,bus=ide.1,drive=main_hdd,bootindex=1 \
  -nic user,model=rtl8139,hostfwd=tcp::10022-:22
```

### GCC
You should not have any problems compiling with _GCC_.

### Clang
Some newer _Clang_ versions (e.g., 15.0.x) may crash when compiling the library, consider using the latest available version. Other than that, you should not have any problems compiling with _Clang_.
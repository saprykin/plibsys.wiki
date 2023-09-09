## GNU/Linux
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------

Debian 8 (x64)             | Intel XE 2017 (x86, x64) | Compiled | Passed
Debian 8 (x64)             | PGI (x64)                | Compiled | Passed
Ubuntu 14.04 LTS (PPC64le) | GCC 4.8.2                | Compiled | Passed
Ubuntu 14.04 LTS (PPC64le) | XL C 13.1.4              | Compiled | Passed
Raspbian 7 (armv6l)        | GCC 4.6.3                | Compiled | Passed
Fedora 38 (s390x)          | GCC 13.2.1               | Compiled | Passed
Fedora 38 (s390x)          | Clang 16.0.6             | Compiled | Passed
Fedora 38 (AArch64)        | GCC 13.2.1               | Compiled | Passed
Fedora 38 (AArch64)        | Clang 16.0.6             | Compiled | Passed

Regular test builds are run on [GitHub Actions](https://github.com/saprykin/plibsys/actions/workflows/actions.yml).

There a lot of _GNU/Linux_ distributions all around the world, and _Fedora_ is used for development and testing builds right now. Please refer to documentation of your distribution to obtain information on how to install or build required software.

[Raspbian](https://www.raspbian.org) is a _Debian_-based _GNU/Linux_ distribution optimized for the _Raspberry Pi_ hardware.

To build _x86_ binaries on a _x64_ host (_GCC_ and _Clang_ only, for _Intel_ compiler you need _x86_ _Parallel Studio (XE)_ version separately) you may need to install additional multilib packages. For example, on _Debian_ it is called `g++-multilib`. After that you should pass `-m32` option to the compilers.

### QEMU and AArch64

_Fedora_ can be installed on emulated/virtualized _AArch64_ hardware of _QEMU_ using the command below:
```
qemu-system-aarch64 \
  -machine virt,accel=hvf,highmem=off \
  -cpu host -smp 2 -m 2048 \
  -display default,show-cursor=on \
  -device intel-hda -device hda-output \
  -device qemu-xhci \
  -device nec-usb-xhci,id=usb-bus \
  -device usb-tablet,bus=usb-bus.0 \
  -device usb-kbd,bus=usb-bus.0 \
  -device virtio-net-pci,netdev=net0 \
  -device virtio-gpu-pci \
  -netdev user,id=net0,ipv6=off,hostfwd=tcp::10022-:22 \
  -drive if=pflash,format=raw,unit=0,file=edk2-aarch64-code.fd,readonly=on \
  -drive if=pflash,format=raw,unit=1,file=edk2-arm-vars.fd,discard=on \
  -drive if=none,media=cdrom,id=cd_main,file=install-fedora-38.iso,readonly=on \
  -device usb-storage,drive=cd_main,removable=true,bootindex=0,bus=usb-bus.0 \
  -drive if=none,media=disk,id=hdd_main,file=linux.qcow2,discard=unmap,detect-zeroes=unmap \
  -device virtio-blk-pci,drive=hdd_main,bootindex=1
```
This is a scenario of virtualized machine running on _AArch64_ hardware (_Apple M1/M2_). Note that _UEFI_ firmware is required in this case.

### QEMU and s390x

_Fedora_ can be installed on emulated _s390x_ hardware of _QEMU_ using the command below:
```
qemu-system-s390x -machine s390-ccw-virtio -cpu max,zpci=on,msa5-base=off \
  -serial telnet::4441,server -display none -m 2048 \
  --cdrom install-fedora.iso \
  -drive file=s390x.img,format=raw
```
To run installed distribution, another command can be used:
```
qemu-system-s390x -M s390-ccw-virtio -m 2048 \
  -cpu max,zpci=on,msa5-base=off -smp 2 \
  -serial telnet::4441,server \
  -display none \
  -drive file=s390x.img,if=none,id=drive-virtio-disk0,format=raw,cache=none \
  -device virtio-blk-ccw,devno=fe.0.0001,drive=drive-virtio-disk0,id=virtio-disk0,bootindex=1 \
  -nic user,hostfwd=tcp::10022-:22
```


### GCC
You should not have any problems compiling with _GCC_.

### Clang
You should not have any problems compiling with _Clang_.

**Note.** It seems that default _Clang_ 3.5.0 package in _Debian_ repository has a bug with int-char type cast. Use _Clang_ 3.4.2 instead.

### Intel
_Intel_ C/C++ compiler is a part of the [Intel Parallel Studio (XE)](https://software.intel.com/en-us/intel-parallel-studio-xe) which is a commercial software. But you may have a possibility to [get it for free](https://software.intel.com/en-us/qualify-for-free-software), at least for _GNU/Linux_. On some old distributions you may encounter problems with _Parallel Studio (XE)_ installation due to _wget_ security certificates check for _Intel_'s site. To fix it you can edit an installation script and pass `--no-check-certificate` option to _wget_ everywhere in the script. You should also setup `LD_LIBRARY_PATH` variable to make _Intel_ libraries available for dynamic linker to run compiled binaries.

### XL C
_IBM XL C_ compiler builds the library without any problem. Note that there are two versions of the _XL C_ compilers: general and thread-safe, the latter one has `_r` suffix in its name and is highly recommended to use.

### PGI
You should not have any problems compiling with _PGI_.

### Cray
_CMake_ has improved support for _Cray_ environment starting from version 3.5, thus it is recommended to use a new version if possible. By default _Cray_ uses static linking for libraries, but if you still want to build a shared one as well, perform `export CRAYPE_LINK_TYPE=dynamic` before configuring the library.

Usually you compile binaries on a special terminal, thus to produce an optimized binary for a compute node you need to cross-compile. This is done by passing `-DCMAKE_SYSTEM_NAME=CrayLinuxEnvironment` while configuring the library.

Some tips for software compilation on _Cray_ are available [here](http://docs.cray.com/books/S-2801-1608/S-2801-1608.pdf).
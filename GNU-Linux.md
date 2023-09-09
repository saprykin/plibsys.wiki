## GNU/Linux
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
Debian Sid (x64)           | GCC 6.4.0 (x64)          | Compiled | Passed
Debian Sid (x64)           | GCC 7.3.0 (x64)          | Compiled | Passed
Debian Sid (x64)           | GCC 8.1.0 (x64)          | Compiled | Passed
Debian Sid (x64)           | Clang 3.9.1 (x64)        | Compiled | Passed
Debian Sid (x64)           | Clang 4.0.1 (x64)        | Compiled | Passed
Debian Sid (x64)           | Clang 5.0.2 (x64)        | Compiled | Passed
Debian Sid (x64)           | Clang 6.0.0 (x64)        | Compiled | Passed
Debian 8 (x64)             | Intel XE 2017 (x86, x64) | Compiled | Passed
Debian 8 (x64)             | PGI (x64)                | Compiled | Passed
Debian 8.4 (PPC32be)       | GCC 4.9.2                | Compiled | Passed
Ubuntu 14.04 LTS (PPC64le) | GCC 4.8.2                | Compiled | Passed
Ubuntu 14.04 LTS (PPC64le) | XL C 13.1.4              | Compiled | Passed
Raspbian 7 (armv6l)        | GCC 4.6.3                | Compiled | Passed
Fedora 38 (s390x)          | GCC 13.2.1               | Compiled | Passed
Fedora 38 (s390x)          | Clang 16.0.6             | Compiled | Passed

Regular test builds are run on [Travis CI](https://travis-ci.org/saprykin/plibsys).

There a lot of _GNU/Linux_ distributions all around the world, you can choose whatever you want. _Debian_ is used for test builds thanks to its huge packages database and easy-to-use concept. Please refer to documentation of your distribution to obtain information on how to install or build required software.

[Raspbian](https://www.raspbian.org) is a _Debian_-based _GNU/Linux_ distribution optimized for the _Raspberry Pi_ hardware.

To build _x86_ binaries on a _x64_ host (_GCC_ and _Clang_ only, for _Intel_ compiler you need _x86_ _Parallel Studio (XE)_ version separately) you may need to install additional multilib packages. For example on _Debian_ it is called `g++-multilib`. After that you should pass `-m32` option to the compilers.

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
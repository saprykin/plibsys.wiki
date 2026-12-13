### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
8.0 (x64) | GCC 16.1.0 (x64)   | Compiled | Passed
8.0 (x64) | Clang 22.1.6 (x64) | Compiled | Passed

### Installation

_OpenBSD_ can be downloaded from the official [page](https://www.openbsd.org/ftp.html). After installation you should manually configure package repository. Read [more](http://www.openbsd.org/faq/faq15.html) about package management on _OpenBSD_. _GCC_ and _Clang_ are both distributed through the packages.

_OpenBSD_ does not support multilib configuration so you cannot build and run _x86_ binaries on _x64_ machine.

### QEMU

_OpenBSD_ can be run in _QEMU_, see an example command below:
```
qemu-system-x86_64 -m 2048 -M pc -smp cpus=2,sockets=1,cores=2,threads=1 \
  -drive media=cdrom,if=none \
  -drive file=openbsd.qcow2 \
  -nic user,model=rtl8139,hostfwd=tcp::10022-:22
```

### GCC
You should not have any problems compiling with _GCC_.

### Clang
You should not have any problems compiling with _Clang_.
### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
14.0 (x64)     | GCC 4.8.5 (x64)         | Compiled | Passed
14.0 (x64)     | GCC 13.2.0 (x64)        | Compiled | Passed
14.0 (x64)     | Clang 17.0.6 (x86, x64) | Compiled | Passed
14.0 (AArch64) | Clang 17.0.6            | Compiled | Passed   

### Installation

_FreeBSD_ can be downloaded from the official [page](https://www.freebsd.org/where.html). After installation you can use available binary packages or build ports from source to get required software. Read [more](https://www.freebsd.org/doc/handbook/ports.html) about package management on _FreeBSD_. _GCC_ and _Clang_ are all distributed through the packages.

To compile and run _x86_ software on _x64_ host you need to install _lib32_ package first (can be also done in more recent versions of the installer). You can download archive from the [ftp](ftp://ftp.freebsd.org/pub/FreeBSD/releases/amd64/) and install it manually using `tar -xfp lib32.txz` command. Pass `-m32` flag to compilers for _x86_ target. Latest versions of _FreeBSD_ use _Clang_ as default compiler, so you may need to build your own _GCC_ with _x86_ target support.

### QEMU and x64

_FreeBSD_ can be run in _QEMU_, see example for _x64_ build below:
```
qemu-system-x86_64 -m 2048 -M pc -smp cpus=2,sockets=1,cores=2,threads=1 \
  -drive media=cdrom,if=none \
  -drive file=freebsd.qcow2 \
  -nic user,model=e1000,hostfwd=tcp::10022-:22
```

### QEMU and AArch64

_FreeBSD_ runs well on _AArch64_ machines, refer to [FreeBSD wiki](https://wiki.freebsd.org/arm64/QEMU) for more information and examples. Below is an example for _Apple_ M1/M2 machines:
```
qemu-system-aarch64 -m 2048M -cpu host -M virt,accel=hvf \
        -bios edk2-aarch64-code.fd \
        -serial telnet::4444,server \
        -nographic \
        -drive if=virtio,file=freebsd.qcow2.aarch64,id=hd0 \
        -drive media=cdrom,if=none \
        -device virtio-net,netdev=net0 \
        -netdev user,id=net0
```

### GCC
You should not have any problems compiling with _GCC_.

### Clang
You should not have any problems compiling with _Clang_.
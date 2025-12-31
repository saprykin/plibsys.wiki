### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
10.1 (x64) | GCC 6.5.0 (x64)         | Compiled | Passed
10.1 (x64) | GCC 7.5.0 (x64)         | Compiled | Passed
10.1 (x64) | GCC 14.3.0 (x64)        | Compiled | Passed
10.1 (x64) | Clang 19.1.7 (x86, x64) | Compiled | Passed

### Installation

_NetBSD_ can be downloaded from the official [page](https://www.netbsd.org/releases/). After installation you can configure repository for [pkksrc](https://www.netbsd.org/docs/pkgsrc/using.html) with binary and source based packages to get required software. Read [more](https://www.netbsd.org/docs/pkgsrc/) about package management on _NetBSD_. _GCC_ and _Clang_ are both distributed through the packages.

In some cases, it may take very long time to download binary packages due to IPv6. To fix it, add the following into `/etc/rc.conf`:
```
ip6addrctl=YES
ip6addrctl_policy=ipv4_prefer
```
and restart the service with `service ip6addrctl restart`.

### QEMU

_NetBSD_ can be run in _QEMU_, see an example command below:
```
qemu-system-x86_64 -m 1024 -M q35 -smp cpus=1,sockets=1,cores=1,threads=1 \
  -drive if=none,media=disk,id=hdd_main,file=netbsd.qcow2 \
  -device ide-hd,bus=ide.1,drive=hdd_main,bootindex=1 \
  -drive if=none,media=cdrom,id=cd_main,readonly=on \
  -device ide-cd,bus=ide.0,drive=cd_main,bootindex=0 \
  -nic user,model=e1000,hostfwd=tcp::10022-:22
```

### GCC
You should not have any problems compiling with _GCC_.

### Clang
You should not have any problems compiling with _Clang_.
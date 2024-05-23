### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
R1.hrev57736 (x64) | GCC 13.2.0   | Compiled | Passed
R1.hrev57736 (x64) | Clang 17.0.6 | Compiled | Passed

### About

[Haiku](https://www.haiku-os.org) is an open source operating system inspired by discontinued [BeOS](https://en.wikipedia.org/wiki/BeOS) which targets personal computing. It is being developed as a binary compatible replacement for _BeOS_.

### Installation

_Haiku_ is available for [download](https://download.haiku-os.org) in several variants. You should choose between stable version (R1.B4) and nightly builds (possibly unstable and broken). I highly recommend to use the latest version as it has significant improvements over the stable release.

As _Haiku_ claims binary compatibility with _BeOS_ it is shipped in hybrid variant with both old _GCC_ 2.95.3 and a newer versions of _GCC_ (4 and above). By default the hybrid version uses old _GCC_ but you can switch to a new one with `setgcc x86 gcc4` command on older stable builds and `setarch x86` on a nightly build. There are also non-hybrid variants including some other architectures, but they are claimed to be officially unsupported.

_Haiku_ has a package system for [application management](https://www.haiku-os.org/docs/userguide/en/applications.html). Older stable versions have a limited [package management](https://www.haiku-os.org/guides/daily-tasks/install-applications) support mostly using a script or zipped archives. Development version has a great package management support using [HaikuDepot](https://www.haiku-os.org/docs/userguide/en/applications/haikudepot.html) GUI application or `pkgman` command line tool, repositories provide a vast number of software, including modern versions of _GCC_, _Clang_, _CMake_.

There is [bug](https://dev.haiku-os.org/ticket/12755) in readdir_r() implementation, so it is another one reason to use the latest nightly build.

### QEMU

_Haiku_ can be run in _QEMU_, see an example command below:
```
qemu-system-x86_64 -m 2048 -M pc \
  -drive media=cdrom,if=none \
  -drive file=haiku.qcow2 \
  -nic user,model=rtl8139,hostfwd=tcp::10022-:22
```

### GCC
You should not have any problems compiling with _GCC_.

### Clang
You may need to pass _Clang_ include directory explicitly, i.e. with `-DCMAKE_C_FLAGS="-I/boot/system/lib/x86/clang/5.0.0/include"`. On newer versions of _Haiku_, `-fPIC` option maybe needed for `CMAKE_C_FLAGS` and `CMAKE_CXX_FLAGS`.
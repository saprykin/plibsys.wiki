## NetBSD
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
9.3 (x64) | GCC 6.5.0 (x64)         | Compiled | Passed
9.3 (x64) | GCC 7.5.0 (x64)         | Compiled | Passed
9.3 (x64) | GCC 12.2.0 (x64)        | Compiled | Passed
9.3 (x64) | Clang 15.0.7 (x86, x64) | Compiled | Passed

_NetBSD_ can be downloaded from the official [page](https://www.netbsd.org/releases/). After installation you can configure repository for [pkksrc](https://www.netbsd.org/docs/pkgsrc/using.html) with binary and source based packages to get required software. Read [more](https://www.netbsd.org/docs/pkgsrc/) about package management on _NetBSD_. _GCC_ and _Clang_ are both distributed through the packages. Network can be configured [manually](https://www.netbsd.org/docs/guide/en/chap-net-practice.html) in case VM does not do it automatically.

### GCC
You should not have any problems compiling with _GCC_.

### Clang
You should not have any problems compiling with _Clang_.
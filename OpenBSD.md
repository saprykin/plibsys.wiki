## OpenBSD
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
5.6 (x64) | GCC 4.2.1 (x64)       | Compiled | Passed
5.6 (x64) | Clang 3.5-trunk (x64) | Compiled | Passed

_OpenBSD_ can be downloaded from the official [page](http://www.openbsd.org/ftp.html). After installation you should manually configure package repository. Read [more](http://www.openbsd.org/faq/faq15.html) about package management on _OpenBSD_. _GCC_, _Clang_ and _Boost_ are all distributed through the packages.

_OpenBSD_ doesn't support multilib configuration so you coudn't build and run _x86_ binaries on _x64_ machine.

### GCC
You should not have any problems compiling with _GCC_.

### Clang
You should not have any problems compiling with _Clang_.
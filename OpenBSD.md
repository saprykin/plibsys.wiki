## OpenBSD
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
7.3 (x64) | GCC 11.2.0 (x64)   | Compiled | Passed
7.3 (x64) | Clang 13.0.0 (x64) | Compiled | Passed

_OpenBSD_ can be downloaded from the official [page](http://www.openbsd.org/ftp.html). After installation you should manually configure package repository. Read [more](http://www.openbsd.org/faq/faq15.html) about package management on _OpenBSD_. _GCC_ and _Clang_ are both distributed through the packages.

_OpenBSD_ does not support multilib configuration so you cannot build and run _x86_ binaries on _x64_ machine.

### GCC
You should not have any problems compiling with _GCC_.

### Clang
You should not have any problems compiling with _Clang_.
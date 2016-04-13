## FreeBSD
Configuration
* **Version:** 10.1 (x86).
* **Compilers:** GCC 4.8.5 (x86), Clang 3.4.1 (x86).
* **Status:** Compiled (GCC, Clang).
* **Tests:** Passed (GCC, Clang).

Configuration
* **Version:** 10.2 (x64).
* **Compilers:** GCC 4.8.5 (x64), Clang 3.4.1 (x86, x64).
* **Status:** Compiled (GCC, Clang).
* **Tests:** Passed (GCC, Clang).

_FreeBSD_ can be downloaded from the official [page](https://www.freebsd.org/where.html). After installation you can use available binary packages or build ports from source to get required software. Read [more](https://www.freebsd.org/doc/handbook/ports.html) about package management on _FreeBSD_. _GCC_, _Clang_ and _Boost_ are all distributed through the packages.

To compile and run _x86_ software on _x64_ host you need to install _lib32_ package first. You can download archive from the [ftp](ftp://ftp.freebsd.org/pub/FreeBSD/releases/amd64/) and install it manually using `tar -xfp lib32.txz` command. Pass `-m32` flag to compilers for _x86_ target. Latest versions of _FreeBSD_ use _Clang_ as default compiler, so you may need to build your own _GCC_ with x86 target support.

### GCC
You should not have any problems compiling with _GCC_.

### Clang
You should not have any problems compiling with _Clang_.

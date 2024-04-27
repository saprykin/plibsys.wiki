### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
5.1 (Alpha) | GCC 4.2.3 | Compiled | Passed
5.1 (Alpha) | Compaq 6.5 | Compiled | Passed

### About

_Tru64_ is a 64-bit proprietary operating system for _Alpha_ hardware platform initially developed by _DEC_, _HP_ and _IBM_ under the _Open Software Foundation (OSF)_ initiative. Later _Compaq_ continued its development after _DEC_ acquisition. It is based on the _OSF/1_ operating system, and previously was named as _Digital UNIX_.

### Installation

_CMake_ 2.8.x (it is better to take early versions like 2.8.0) should be compiled easily. But on machines with low memory you can get "out of memory" while compiling _CMake_. It can happen on a file with the list of commands, so to bypass this problem you can split this list into several files and add them into the compilation process. You also need to register all parts of the list in the _CMake_ code (search for the list name in the code). Additionally, compiling some files after bootstrapping process may also lead to "out of memory" situations because of extensive memory usage for template compilation and linkage, at least with the _Compaq_ compiler. To reduce memory pressure, remove `-timplicit_local -no_implicit_include` default _CMake_ compiling options for C++. Be aware that after compiling _CMake_, the packaging stage still may fail; you can use _CMake_ compiled binary straight out of the build directory, though.

There is a [FreeAXP](https://www.migrationspecialties.com/index.php/virtual-systems/alpha/freeaxp) _Alpha_ hardware emulator which supports _Tru64_, but limited to 128 MB RAM.

### GCC
There are some official versions of _GCC_ provided by _HP_ under the name of _gnupro_, but they are quite old like 2.97 or so. You can build your own version of _GCC_ up to 4.8.x, but you can also download the prebuilt version of _GCC_ 4.2.3 from [this announcement](https://mail-index.netbsd.org/pkgsrc-users/2008/02/19/msg000417.html).

To make it working after unpacking to non-standard location (standard is `/usr/local/gcc4`), set the `GCC_EXEC_PREFIX` environment variable to something like that (the trailing backslash is important): `export GCC_EXEC_PREFIX=/home/user/gcc-4.2.3-osf1-5.1b/gcc4/lib/gcc/`. To run compiled software set the `LD_LIBRARY_PATH` environment variable properly also: `LD_LIBRARY_PATH=/home/user/gcc-4.2.3-osf1-5.1b/gcc4/lib`. Note, however, that you would need to fix the headers of _GCC_ as some system headers (i.e., `/usr/include/pthread.h`) are broken. To fix the headers, call the
`/usr/local/gcc4/libexec/gcc/alpha-dec-osf5.1b/4.2.3/install-tools/mkheaders` script, non-standard location of _GCC_ will require to pass installation prefix.

### Compaq
You should not have any problems compiling with _Compaq_. Use _GCC_ to compile tests.

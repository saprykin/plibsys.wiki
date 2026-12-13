### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
7.3.0 (PPC64be) | GCC 13.3.0 (PPC32, PPC64)       | Compiled | Passed
7.3.0 (PPC64be) | Open XL C 17.1.1 (PPC32, PPC64) | Compiled | Passed

_AIX_ is a UNIX-like proprietary _IBM_'s operating system. Usually you can get it only with the hardware from _IBM_.

Use `LIBPATH` variable if `LD_LIBRARY_PATH` is not working ([could happen](http://www-01.ibm.com/support/docview.wss?uid=isg3T1015835) on AIX prior 5.3).

### GCC
By default _GCC_ compiles PPC32 binaries so you should explicitly pass `-maix64` flag to compiler to produce PPC64 binaries. If you are building a static library you should also pass `-X64` option to the _AIX_ native linker, but for the some reasons _CMake_ puts `CMAKE_STATIC_LINKER_FLAGS` (introduced in 2.8.10) variable in wrong order (it should be passed before `cr` parameters). See [this answer](http://stackoverflow.com/questions/5659225/how-to-set-the-options-for-cmake-ar) to make it work properly.

More information about compiling programs with _GCC_ on _AIX_ can be found in [this article](https://web.archive.org/web/20120517175416/http://www.ibm.com/developerworks/aix/library/au-gnu.html). Also lot of useful information regarding _AIX_ development is presented in the free book ["Developing and Porting C and C++ Application on AIX"](http://www.redbooks.ibm.com/redbooks/pdfs/sg245674.pdf).

Consider using modern versions of _CMake_ as they provide better support for _AIX_. As [AIX Toolbox for Open Source Software](https://www.ibm.com/support/pages/aix-toolbox-open-source-software-overview) installs to `/opt/freeware`, it is recommended to add its binary directory to the `PATH` variable. Additionally, environmental variable `OBJECT_MODE` shall be set up to either `32` or `64`, depending on the target architecture.

### Open XL C

Use variable `OBJECT_MODE` to switch between target architecture, and modern _CMake_ (3.23+) to recognize the compiler properly.

### Support
[GCC Compile Farm](https://cfarm.tetaneutral.net/) kindly provides access to _AIX_ machines for testing and development.
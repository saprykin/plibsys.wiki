## macOS
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
Ventura 13.2.1 (M2)       | GCC 12.3.0 (AArch64)         | Compiled | Passed
Ventura 13.2.1 (M2)       | Apple Clang 14.0.0 (AArch64) | Compiled | Passed
Ventura 13.2.1 (M2)       | Intel oneAPI 2021.9.0 (x64)  | Compiled | Passed
High Sierra 10.13.3 (x64) | PGI 18.4 (x64)               | Compiled | Passed
Leopard 10.5.8 (PPC32be)  | Apple GCC 4.2.1              | Compiled | Passed
Leopard 10.5.8 (PPC32be)  | Clang 3.4.0                  | Compiled | Passed

Use `DYLD_LIBRARY_PATH` variable instead of `LD_LIBRARY_PATH`.

### GCC (Apple GCC)
You should not have any problems compiling with _GCC_.

### Clang (Apple Clang)
_Apple Clang_ compiler comes with _Xcode_, all other required packages can be downloaded (or built) using [MacPorts](https://www.macports.org) or [Homebrew](http://www.brew.sh).

On older _macOS_ systems you may have _Apple GCC_ instead of _Apple Clang_.

### Intel
For _Intel_ C/C++ compiler you need to prepare development environment first. Run command like `source /opt/intel/bin/iccvars.sh intel64` with appropriate target architecture (or you will risk to get license errors and broken compiler). After that you should pass compiler parameters to _CMake_: `-DCMAKE_C_COMPILER=icc -DCMAKE_CXX_COMPILER=icpc`.

**Note**. After _Apple_ moved to _Apple Silicon_ chips, _Intel_ is shutting down support for _macOS_ in it's compilers, and as of the second half of 2023, support for classic _Intel_ compilers (_ICC_) is to be dropped for _macOS_.

### PGI
_PGI_ compiler supports only _x86_ shared libraries on _macOS_ so you should use either _x86_ version of the compiler or pass it `-m32` flag. You also need the latest _CMake_ version (at least 3.8.0) as _PGI_ support was [improved](https://gitlab.kitware.com/cmake/cmake/issues/16457).

**Note**. Starting from version 17.4 _x86_ support was removed. It means that you are no longer able to compile shared libraries on _macOS_ with _PGI_ compiler.

**Note**. In version 18.4 support for _x64_ shared libraries on _macOS_ is there.

If you are upgrading your _Xcode_ version after _PGI_ installation, you need to either reinstall _PGI_ or adjust include paths to a new version in `localrc` file located in _PGI_'s `bin` directory. The best way to do that is to run `makelocalrc` script located in the _PGI_'s `bin` directory, i.e.:

`sudo /opt/pgi/osx86/2016/bin/makelocalrc /opt/pgi/osx86/16.10 -l /opt/pgi/license.dat -x`

You need to run this for each of the compiler versions installed.

Starting from _Xcode_ 8.3.x there are potential changes which affect _PGI_ 16.10 linking, thus it is recommended to stick with _Xcode_ 8.2.x for _PGI_ compiler. 
## macOS
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
Sierra 10.12.1 (x64)     | GCC 6.2.0 (x64)              | Compiled | Passed
Sierra 10.12.1 (x64)     | GCC 5.4.0 (x64)              | Compiled | Passed
Sierra 10.12.1 (x64)     | Apple Clang 8.0.0 (x64)      | Compiled | Passed
Sierra 10.12.1 (x64)     | PGI 16.10 (x86)              | Compiled | Passed
El Capitan 10.11.3 (x64) | GCC 5.2.0 (x64)              | Compiled | Passed
El Capitan 10.11.3 (x64) | Apple Clang 7.0.2 (x64)      | Compiled | Passed
El Capitan 10.11.3 (x64) | Intel XE 2016 Update 1 (x64) | Compiled | Passed
Leopard 10.5.8 (PPC32be) | Apple GCC 4.2.1              | Compiled | Passed
Leopard 10.5.8 (PPC32be) | Clang 3.4.0                  | Compiled | Passed

Regular test builds are run on [Travis CI](https://travis-ci.org/saprykin/plibsys).

Use `DYLD_LIBRARY_PATH` variable instead of `LD_LIBRARY_PATH`.

### GCC (Apple GCC)
You should not have any problems compiling with _GCC_.

### Clang (Apple Clang)
_Apple Clang_ compiler comes with _Xcode_, all other required packages can be downloaded (or built) using [MacPorts](https://www.macports.org) or [Homebrew](http://www.brew.sh). But probably you need to build _Boost_ by yourself depending on which compiler was used for compiling packages (usually _Apple Clang_ is used by default). Building _Boost_ on _macOS_ using _GCC_ may be a bit tricky due to Apple's linker differences with GNU's one, perhaps [this tip](http://stackoverflow.com/questions/25346443/how-to-install-boost-with-specified-compiler-say-gcc) or [this one](https://svn.boost.org/trac/boost/ticket/9306) will help you to save a time.

On older _macOS_ systems you may have _Apple GCC_ instead of _Apple Clang_, but rules are remain the same.

### Intel
For _Intel_ C/C++ compiler you need to prepare development environment first. Run command like `source /opt/intel/bin/iccvars.sh intel64` with appropriate target architecture (or you will risk to get license errors and broken compiler). After that you should pass compiler parameters to _CMake_: `-DCMAKE_C_COMPILER=icc -DCMAKE_CXX_COMPILER=icpc`.

### PGI
_PGI_ compiler supports only _x86_ shared libraries on _macOS_ so you should use either _x86_ version of the compiler or pass it `-m32` flag. You also need the latest _CMake_ version (at least 3.8.0) as _PGI_ support was [improved](https://gitlab.kitware.com/cmake/cmake/issues/16457).
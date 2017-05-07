## macOS
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
Sierra 10.12.4 (x64)     | GCC 6.3.0 (x64)              | Compiled | Passed
Sierra 10.12.4 (x64)     | GCC 5.4.0 (x64)              | Compiled | Passed
Sierra 10.12.4 (x64)     | Apple Clang 8.1.0 (x64)      | Compiled | Passed
Sierra 10.12.4 (x64)     | PGI 16.10 (x86)              | Compiled | Passed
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

**Note**. Starting from version 17.4 _x86_ support was removed. It means that you are no longer able to compile shared libraries on _macOS_ with _PGI_ compiler.

If you are upgrading your _Xcode_ version after _PGI_ installation, you need to either reinstall _PGI_ or adjust include paths to a new version in `localrc` file located in _PGI_'s `bin` directory. The best way to do that is to run `makelocalrc` script located in the _PGI_'s `bin` directory, i.e.:

`sudo /opt/pgi/osx86/2016/bin/makelocalrc /opt/pgi/osx86/16.10 -l /opt/pgi/license.dat -x`

You need to run this for each of the compiler versions installed.

Starting from _Xcode_ 8.3.x there are potential changes which affect _PGI_ 16.10 linking, thus it is recommended to stick with _Xcode_ 8.2.x for _PGI_ compiler. 
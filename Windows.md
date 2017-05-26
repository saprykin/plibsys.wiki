## Windows
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
Windows 7 SP1 (x64)  | MinGW GCC 5.3.0 (x86, x64)    | Compiled | Passed
Windows 7 SP1 (x64)  | Clang 3.9.0 (x86, x64)        | Compiled | Passed
Windows 7 SP1 (x64)  | Intel XE 2013 (x86, x64)      | Compiled | Passed
Windows 7 SP1 (x64)  | Visual Studio 2012 (x86, x64) | Compiled | Passed
Windows 7 SP1 (x64)  | Visual Studio 2015 (x86, x64) | Compiled | Passed
Windows XP SP3 (x86) | Visual Studio 2015 (x86)      | Compiled | Passed
Windows XP SP3 (x86) | Borland 5.82 (x86)            | Compiled | Passed
Windows XP SP3 (x86) | Open Watcom 1.9 (x86)         | Compiled | Not run

Regular test builds are run on [AppVeyor](https://ci.appveyor.com/project/saprykin/plibsys).

If you need _IPv6_ support on _Windows XP_ you must enable it manually using the following command: `netsh int ipv6 install`. Without enabled _IPv6_ all calls related to _IPv6_ addresses and sockets will fail.

### MinGW
[MinGW-W64](http://mingw-w64.org/doku.php) is an advance of the original [MinGW](http://www.mingw.org) project to provide _GCC_ support on _Windows_ including 64-bit API. It has easy-to-use online installer where you can select all required packages. You should have no problems with compilation using _MinGW-W64_.

[MSYS2](https://msys2.github.io) provides _POSIX_ environment to build native _Windows_ binaries. After installing core _MSYS2_ distribution you need to install required _MinGW-W64_ toolchains and utilities: look for `mingw-w64-i686-*` and `mingw-w64-x86_64-*` package prefixes. You need at least _GCC_ and `make` utility which provides `mingw32-make` binary. _CMake_ and _Boost_ are also available for the each of toolchains. You may need to explicitly pass to _CMake_ name of the `make` utility and project generator: `-DCMAKE_MAKE_PROGRAM=mingw32-make -G"Unix Makefiles"`. You can read more about _MSYS2_ on its [[page|MSYS]].

_MinGW-W64_ (_GCC_) builds with version greater than 4.9.x may have some problems with optimizations which can lead compiled programs to unpredictable crashes. In that case you can try to compile code with `-fno-aggressive-loop-optimizations` flag (introduced in _GCC_ 4.8.0), or disable optimisations completely (`-O0` flag).

**Note.** You must use _MinGW-W64_ shell to build native binaries, do not use _MSYS2_ shell directly.

### Clang
_Clang_ on _Windows_ is still some sort of an exotic, but the situation is better with the every release. There are three general ways to use _Clang_ on _Windows_:
* Starting from _Visual Studio_ 2015 Update 1 _Microsoft_ offers out-of-the box _Clang_ experience. [Read](https://blogs.msdn.microsoft.com/vcblog/2015/05/01/bringing-clang-to-windows/) about _Clang_ support in _Visual Studio_. You can also [read more](https://blogs.msdn.microsoft.com/vcblog/2015/12/04/clang-with-microsoft-codegen-in-vs-2015-update-1/) about supported features. Actually it is a _Clang_ parser with _Visual Studio_'s code generator and optimizer. This way has problems with _Boost_ compiling (it seems that _Boost_ treats such a compiler as pure _MSVC_).
* Official [Windows builds](http://llvm.org/releases/download.html) of _Clang_ add custom toolsets into _Visual Studio_ (i.e. `LLVM-vs2014`), as well as precompiled _Clang_ binaries. In the newer versions of _CMake_ you can pass a toolset name using `-T` option. This way you can use original _Clang_ compiler for _Visual Studio_ projects. Latest _CMake_ refuses to work with these toolsets. But you can also use _Clang_ binaries directly, do not forget that you need the _MSVC_-like frontend binary `clang-cl.exe`, not the `clang.exe` or `clang++.exe`. Just use a _Visual Studio_ generator and replace the _C_ compiler variable `CMAKE_C_COMPILER` with _Clang_ one.
* _MSYS2_ provides prebuilt packages of the latest _Clang_ versions. Use `pacman` to install it. It is a native _Clang_ compiler and the most easiest and good working path. Though it is working only for _x64_ builds.

If you are going to build _Clang_ by yourself [this manual](http://here-be-braces.com/blog/building-clang-natively-on-windows-mingw) is quite a good starting point.

### Intel
Using _Intel_ C/C++ compiler is straightforward: setup development environment using supplied scripts with appropriate _Visual Studio_ version and target architecture (_Intel_ doesn't supply linker). Run _CMake_ from the prepared environment and point out path to _Intel_ C/C++ compiler for selected target architecture.

### Visual Studio
Easiest way to integrate the library into the _Visual Studio_ is to use [vcpkg](https://github.com/Microsoft/vcpkg) packaging tool which provides lot of packages out of the box. It supports builds for _Visual Studio_ 2015 and 2017.

Using _Visual Studio_ is really easy: run _CMake_, choose required solution generator, run it and open generated solution in _Visual Studio_.

### Open Watcom
[Open Watcom](http://www.openwatcom.org) is an open source compiler with cross-compiling support. It is [not officially supported](https://svn.boost.org/trac/boost/ticket/718) by _Boost_ so I'm not able to run tests though the library itself compiles fine.

### Borland
[Borland C++](https://en.wikipedia.org/wiki/Borland_C%2B%2B) is a compiler developed by [Borland](https://en.wikipedia.org/wiki/Borland) and [CodeGear](https://en.wikipedia.org/wiki/CodeGear). Now it is developed by [Embarcadero](https://en.wikipedia.org/wiki/Embarcadero_Technologies). I do not recommend you to use versions prior 5.7 (_Borland C++ Builder 2006_) because they have brain-damaged socket subsystem implementation which is not fully compatible with _WinSock2_ behavior. Those old versions are not fully supported by _Boost_.
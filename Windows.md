### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
Windows 11 (ARM64)   | Visual Studio 2022 (ARM64)           | Compiled | Passed
Windows 11 (ARM64)   | Clang 16.0.5 (ARM64)                 | Compiled | Passed
Windows 10 (x64)     | Visual Studio 2019 (x86, x64)        | Compiled | Passed
Windows 10 (x64)     | Visual Studio 2017 (x86, x64)        | Compiled | Passed
Windows 10 (x64)     | Clang 17.0.1 (x64)                   | Compiled | Passed
Windows 10 (x64)     | Clang-cl 18.1.6 (x64).               | Compiled | Passed
Windows 7 SP1 (x64)  | MinGW GCC 5.3.0 (x86, x64)           | Compiled | Passed
Windows 7 SP1 (x64)  | Clang 3.9.0 (x86, x64)               | Compiled | Passed
Windows 7 SP1 (x64)  | Intel XE 2013 (x86, x64)             | Compiled | Passed
Windows 7 SP1 (x64)  | Visual Studio 2012 (x86, x64)        | Compiled | Passed
Windows 7 SP1 (x64)  | Visual Studio 2015 (x86, x64)        | Compiled | Passed
Windows XP SP3 (x86) | Visual Studio 2015 (x86)             | Compiled | Passed
Windows XP SP3 (x86) | Borland 5.82 (x86)                   | Compiled | Passed
Windows XP SP3 (x86) | Open Watcom 1.9 (x86)                | Compiled | Passed

Regular test builds are run on [AppVeyor](https://ci.appveyor.com/project/saprykin/plibsys).

If you need _IPv6_ support on _Windows XP_ you must enable it manually using the following command: `netsh int ipv6 install`. Without enabled _IPv6_ all calls related to _IPv6_ addresses and sockets will fail.

### MinGW
[MinGW-w64](https://www.mingw-w64.org) is the advance of the original _MinGW_ project to provide _GCC_ support on _Windows_ including 64-bit API. It has easy-to-use online installer where you can select all required packages. You should have no problems with compilation using _MinGW-w64_.

[MSYS2](https://www.msys2.org) provides _POSIX_ environment to build native _Windows_ binaries. After installing core _MSYS2_ distribution you need to install required _MinGW-w64_ toolchains and utilities: look for `mingw-w64-i686-*` and `mingw-w64-x86_64-*` package prefixes. You need at least _GCC_ and `make` utility which is provided by the `mingw-w64-make` package. _CMake_ is also available for the each of toolchains. You can read more about _MSYS2_ on its [[page|MSYS]].

_MinGW-w64_ (_GCC_) builds with version greater than 4.9.x may have some problems with optimizations which can lead compiled programs to unpredictable crashes. In that case you can try to compile code with `-fno-aggressive-loop-optimizations` flag (introduced in _GCC_ 4.8.0), or disable optimisations completely (`-O0` flag).

**Note.** You must use _MinGW-w64_ shell to build native binaries, do not use _MSYS2_ shell directly.

### Clang

There are multiple general ways to use _Clang_ on _Windows_, including:
* Starting from _Visual Studio_ 2015 Update 1, _Microsoft_ offers out-of-the box _Clang_ experience. [Read](https://learn.microsoft.com/en-us/cpp/build/clang-support-msbuild?view=msvc-170) about _Clang_ support in _Visual Studio_. You can also [read more](https://blogs.msdn.microsoft.com/vcblog/2015/12/04/clang-with-microsoft-codegen-in-vs-2015-update-1/) about supported features. Actually it is a _Clang_ parser with _Visual Studio_'s code generator and optimizer. When using _CMake_ to configure a project, pass `ClangCL` or `clang-cl` toolset name via the `-T` option, depending on _Visual Studio_ version and installed _LLVM_.
* Official [Windows builds](http://llvm.org/releases/download.html) of _LLVM_ provide precompiled binaries. These binaries can be used directly in _Visual Studio_ development shell with `nmake` generator. Note that _LLVM_ also comes with _MSVC_-compatible driver called `clang-cl` which can be used as a drop-in replacement for _MSVC_ compiler. An alternative way is to use a custom _LLVM_ installation starting from _Visual Studio_ 2019, refer to [instructions](https://devblogs.microsoft.com/cppblog/clang-llvm-support-in-visual-studio/).
* _MSYS2_ provides prebuilt packages of the latest _Clang_ versions. Use `pacman` to install it.

If you are going to build _Clang_ by yourself, [this manual](https://clang.llvm.org/get_started.html) is a good starting point.

### Intel
Using _Intel_ C/C++ (Classic) compiler is straightforward: setup development environment using supplied scripts with appropriate _Visual Studio_ version and target architecture (_Intel_ does not supply linker). Run _CMake_ from the prepared environment and point out path to _Intel_ C/C++ compiler for selected target architecture.

### Visual Studio
Easiest way to integrate the library into the _Visual Studio_ is to use [vcpkg](https://github.com/Microsoft/vcpkg) packaging tool which provides lot of packages out of the box.

Using _Visual Studio_ is straightforward: run _CMake_, choose required solution generator, run it and open generated solution in _Visual Studio_. Alternatively, a development shell can be used with `nmake` or `msbuild` tools.

### Open Watcom
[Open Watcom](http://www.openwatcom.org) is an open source compiler with cross-compiling support. Works without issues.

### Borland
[Borland C++](https://en.wikipedia.org/wiki/Borland_C%2B%2B) is a compiler developed by [Borland](https://en.wikipedia.org/wiki/Borland) and [CodeGear](https://en.wikipedia.org/wiki/CodeGear). Now it is developed by [Embarcadero](https://en.wikipedia.org/wiki/Embarcadero_Technologies). Versions prior 5.7 (_Borland C++ Builder 2006_) are not recommended because they have brain-damaged socket subsystem implementation which is not fully compatible with _WinSock2_ behaviour.
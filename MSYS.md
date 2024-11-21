### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
Windows 10 (MSYS)       | GCC 13.3.0 (x64)       | Compiled | 25/28
Windows 10 (UCRT64)     | GCC 14.2.0 (x64)       | Compiled | Passed
Windows 10 (CLANG32)    | Clang 19.1.3 (x86)     | Compiled | Passed
Windows 10 (CLANG64)    | Clang 19.1.3 (x64)     | Compiled | Passed
Windows 11 (CLANGARM64) | Clang 18.1.6 (AArch64) | Compiled | Passed
Windows 10 (MINGW32)    | GCC 14.2.0 (x86)       | Compiled | Passed
Windows 10 (MINGW32)    | Clang 19.1.3 (x86)     | Compiled | Passed
Windows 10 (MINGW64)    | GCC 14.2.0 (x64)       | Compiled | Passed
Windows 10 (MINGW64)    | Clang 19.1.3 (x64)     | Compiled | Passed

### About

MSYS had been started as a _MinGW_ add-on and was forked from the _Cygwin_. Its main goal was to provide _POSIX_ environment to build native _Windows_ binaries, not to run them in _POSIX_ environment. [MSYS2](https://msys2.github.io) is a modern version which aims to be as closest to _Cygwin_ current state as possible, plus it offers great package management through the ported `pacman` utility from _Arch Linux_. Moreover, _MSYS2_ provides package build infrastructure to maintain them in an updated state.

Please, do not confuse _MSYS2_ with _Cygwin_ because they have different goals. You can read more about their differences [here](https://www.msys2.org/docs/what-is-msys2/).

### Installation

To read about _MSYS2_ installation and package management refer to [installation manual](https://www.msys2.org/).

**Note.** As _MSYS2_ is a build environment and it lacks `cygserver` support from the _Cygwin_, there is no mean to use IPC related calls (semaphores, shared memory and buffer). This functionality is not runnable under the _MSYS2_, and a few related tests would fail, as expected.

_MSYS2_ provides multiple runtime [environments](https://www.msys2.org/docs/environments/) with different sets of compilers and targeting different architectures. In general, when building _CMake_-based projects with _MSYS2_, it is preferable to use _Ninja_ build system. Both _CMake_ and _Ninja_, as well as required compilers must be installed in the corresponding environment, see [list](https://packages.msys2.org/package/) of available packages.
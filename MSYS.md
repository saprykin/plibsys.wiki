### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
MSYS2 on Windows 7 SP1 (x64) | GCC 5.3.0 (x86, x64) | Compiled | Passed

### About

[MSYS](http://www.mingw.org/wiki/msys) had been started as a _MinGW_ add-on and was forked from the _Cygwin_. Its main goal was to provide _POSIX_ environment to build native _Windows_ binaries, not to run them in _POSIX_ environment. [MSYS2](https://msys2.github.io) is a modern version which aims to be as closest to _Cygwin_ current state as possible, plus it offers great package management through the ported `pacman` utility from the _Arch Linux_. More over, _MSYS2_ provides package build infrastructure to maintain them in an updated state. That is _MSYS2_ is a preferable choice.

Please, do not confuse _MSYS_ with _Cygwin_ because they have different goals. You can read more about their differences [here](https://sourceforge.net/p/msys2/wiki/How%20does%20MSYS2%20differ%20from%20Cygwin/).

### Installation

To read about _MSYS2_ installation and package management refer to [installation manual](https://sourceforge.net/p/msys2/wiki/MSYS2%20installation/).

**Note.** As _MSYS_ is a build environment and it lacks `cygserver` support from the _Cygwin_ there is no mean to use IPC related calls (semaphores, shared memory and buffer). This functionality is not runnable under the _MSYS_.
### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
Windows 10 (x64)   | GCC 15.0.0 (x64) | Compiled | Passed

### About

[Cygwin](https://www.cygwin.com) is some sort of _UNIX_ API emulation under the _Windows_ so you do not need to modify existing UNIX-driven code. It has easy-to-use online installer with all required packages (including _CMake_). If you need to add more packages after installation re-run the installer again and check required packages.

### Installation

You need to install _cygrunsrv_ package in order to emulate _IPC_ related API. After package installation run `cygserver-config` to initialize configuration file and then `net start cygserver` or `cygrunsrv -S cygserver`.
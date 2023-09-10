### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
10.3.1 (AArch32) | GCC 4.6.3 (AArch32) | Compiled | Not run
10.3.1 (x86) | GCC 4.6.3 (x86) | Compiled | Not run

### About

[BlackBerry 10](https://en.wikipedia.org/wiki/BlackBerry_10) is a _BlackBerry_'s proprietary operating system for mobile devices. It is based on _QNX_ operating system. It provides true multitasking and some other notable features like gesture-based control and _BlackBerry Hub_.

**Note**. _BackBerry 10_ was discontinued in 2018, making _IDE_ and native _SDKs_ unavailable for downloading. No testing is performed for _BlackBerry 10_.

### Installation

_BlackBerry 10_ supports several ways to develop applications, like native-based and _Android_ runtime. For native development _SDK_ is required. Native _SDK_ along with _Eclipse_-based _Momentics_ _IDE_ could be downloaded from _BlackBerry_'s [website](https://developer.blackberry.com/native/downloads/). For native development a simulator is also available, which runs as _VMware_ _x86_-based virtual machine. Thus, you can compile a _BlackBerry_ native project for both _ARM_ and _x86_ architectures.

Cross-compiling is used for _BlackBerry 10_ devices. That means that you need to provide a so called toolchain file for _CMake_. A reference toolchain file for _BlackBerry 10_ is available within the library distribution, see `platforms/bb10-qcc` directory.

**Note**. Before attempting to compile anything, you must activate development environment (variables). This is done by invoking a corresponding script from _SDK_.

To cross-compile the library for _BlackBerry 10_ you need to issue a command similar to below:

`cmake -DCMAKE_TOOLCHAIN_FILE=<path_to_library>/platforms/bb10-qcc/blackberry.cmake <path_to_library>`

Testing software on _BlackBerry 10_ is a bit tricky, thus all functionality is not tested, but as _BlackBerry 10_ itself based on _QNX_, everything should work.
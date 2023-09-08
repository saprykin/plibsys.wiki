# Overview
_plibsys_ is a cross-platform system C library with some helpful routines. Its main purpose is to provide operating system abstraction layer for the higher level software. It is designed to be lightweight and memory efficient as well as easy to use. It was tested on a wide range of operating systems, architectures and compilers to deliver as much errorless and robust code as possible.

## Building
[CMake](https://linkify.me/5XUs2Ms) is used throughout the whole configuration and building process. Read more about [[building|Building library]].

To build on _OpenVMS_ refer to separate [instructions](https://github.com/saprykin/plibsys/master/platforms/vms-general/README.md).

## Testing
[CTest](https://www.cmake.org/Wiki/CMake/Testing_With_CTest) from _CMake_ is used for tests management. Read more about [[testing|Building tests]].

To run tests on _OpenVMS_ refer to separate [instructions](https://github.com/saprykin/plibsys/tree/master/platforms/vms-general).

## Platforms
You can easily create [[custom platforms|Custom platform]] and modify existing for additional tuning and porting. Read more about [[supported platforms|Platform support]].

## Features
[[Thread names|Thread names]]

## Other
[[SSH with old systems|SSH with old systems]]
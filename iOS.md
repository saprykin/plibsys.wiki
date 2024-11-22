### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
Xcode 16.1 | AppleClang 16.0.0 | Compiled | Not run

### About

_iOS_ is a proprietary mobile operating system developed by [Apple](https://en.wikipedia.org/wiki/Apple). _iOS_ is based on _Darwin (BSD)_ kernel. It was developed by _Apple_ to power its own hardware (mobile devices) and was presented in 2007. Supports natively _Swift_ and _Objective-C_ programming languages. Ported to several hardware platforms (_ARM_, _ARM64_, _x86_ and _x64_).

### Installation

The development for _iOS_ is done using cross-compilation tools through officially supplied _SDKs_ and [Xcode](https://developer.apple.com/xcode/) IDE. Usually you install the latest versions of them through the _App Store_.

### Building

Newer versions of _CMake_ for _iOS_ cross-compilation are recommended. Initial (built-in) support for _iOS_ was added in _CMake_ 3.14, please refer to [documentation](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html#cross-compiling-for-ios-tvos-or-watchos). The same toolchain is capable of building for _tvOS_, _visionOS_ and _watchOS_.

### Testing

_Apple_ does not provide direct access to the device or simulator to launch test executables.

### References

* [Apple Developer](https://developer.apple.com) page.
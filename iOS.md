## iOS
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
Xcode 9.3 | AppleClang 9.1.0 | Compiled | Not run

### About

_iOS_ is a proprietary mobile operating system developed by [Apple](https://en.wikipedia.org/wiki/Apple). _iOS_ is based on _Darwin (BSD)_ kernel. It was developed by _Apple_ to power its own hardware (mobile devices) and was presented in 2007. Supports natively _Swift_ and _Objective-C_ programming languages. Ported to several hardware platforms (_ARM_, _ARM64_, _x86_ and _x64_).

### Installation

The development for _iOS_ is done using cross-compilation tools through officially supplied _SDKs_ and [Xcode](https://developer.apple.com/xcode/) IDE. Usually you install the latest versions of them through the _App Store_.

### Building

Newer versions of _CMake_ for _iOS_ cross-compilation are recommended. Consider using _CMake_ versions 3.10.x and above. _CMake_ doesn't have built-in support for _iOS_ cross-compilation, thus you need to use supplied toolchain file.

In order to properly target device family, you need to specify several _CMake_ variables during the configuration stage. Variable `IOS_PLATFORM` defines target _iOS_ platform:
* `OS` for _iOS_ (_ARMv7_, _ARMv7s_, _ARM64_)
* `SIMULATOR` for _iPhone Simulator_ (_x86_)
* `SIMULATOR64` for _iPhone Simulator_ (_x64_)
* `TVOS` for _tvOS_ (_ARM64_)
* `SIMULATOR_TVOS` for _Apple TV Simulator_ (_x64_)
* `WATCHOS` for _watchOS_ (_ARMv7k_)
* `SIMULATOR_WATCHOS` for _watchOS Simulator_ (_x86_)
* `SIMULATOR64_WATCHOS` for _watchOS Simulator_ (_x64_)

You may want to override set of default target architectures. Use _CMake_ variable `IOS_ARCH` with space-separated list of architectures. Supported architectures: `armv7`, `armv7s`, `armv7k`, `arm64`, `i386`, `x86_64`. For example, to target only 32-bit _ARM_, use `-DIOS_ARCH="armv7 armv7s"`. But you need to understand which architectures are compatible with which platform.

To setup minimum version for deployment target, use `IOS_DEPLOYMENT_TARGET` variable.

You can also enable or disable certain technologies while compiling through corresponding _CMake_ flags:
* `ENABLE_BITCODE` for _Bitcode_ support
* `ENABLE_ARC` for _ARC_ support

Again, you need to understand that not all of these options can be enabled for each platform. For example, it doesn't make sense to enable _Bitcode_ for simulators.

Here is an example of how to configure the library for _iOS_ with full _ARM_ support, enabled _Bitcode_ and _ARC_:

`cmake -DCMAKE_TOOLCHAIN_FILE=<path_to_library_sources>/platforms/ios-clang/ios.cmake -DIOS_PLATFORM="OS" -DIOS_ARCH="armv7 armv7s arm64" -DENABLE_BITCODE=ON -DENABLE_ARC=ON <path_to_library_sources>`

### Testing

_Apple_ doesn't provide direct access to the device or simulator to launch test executables.

### References

* [Apple Developer page](https://developer.apple.com).
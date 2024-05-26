### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
14.0 Upside Down Cake (AArch64) | Clang 17.0.2 | Compiled | 25/28

### About

_Android_ is an open-source mobile operating system developed by [Google](https://en.wikipedia.org/wiki/Google). Though it is considered to be open-source, but lot of manufacturers (including _Google_ itself) supply proprietary components. _Android_ is based on the modified version of _GNU/Linux_ kernel plus other open-source software. It was initially developed by _Android Inc._ from 2005, and then by _Google_ releasing the first version in 2008. _UI_ is written in _Java_, while the core in _C/C++_. _Android_ was ported to numerous hardware architectures and platforms, including _ARM_, _x86_, _MIPS_.

### Installation

In general, the development for _Android_ is done using cross-compilation tools and officially supplied [Android Studio](https://developer.android.com/studio/index.html). _SDK_ is used to develop _GUI_-based applications with _Java_ and comes with _Android Studio_, while for native (_C/C++_) development [NDK](https://developer.android.com/ndk/index.html) is used. There are generally two ways to get the required software for _Android_ development:
* Use _Android Studio_ where you can download required versions of _SDK_, _NDK_ and emulators.
* Use [sdkmanager](https://developer.android.com/studio/command-line/sdkmanager.html) tool separately to do the same from the command line.

The recommended way to manage _Android_ development is using _Android Studio_. Though it is possible to work from the command line, as well. The following steps describe how to install everything using _sdkmanager_.

[Download](https://developer.android.com/studio/index.html) and unpack _SDK_ tools only. Then you can use `sdkmanager` tool to install _NDK_:

`sdkmanager ndk-bundle`

To communicate with device or emulator (upload binaries, execute binaries, etc.) a special tool called [Android Debug Bridge](https://developer.android.com/studio/command-line/adb.html), or simply _ADB_, is used. It comes with `platform-tools` package. For emulator you need to install the package `emulator`, as well as system images you want to used with the emulator. For example, to be able to launch _x86_ emulator with _Android_ and _Google API_ version 33, install system image package `system-images;android-33;google_apis;x86_64`.

**Note**: To have root access to the emulator, you must use `google_apis`, not the `google_apis_playstore`. You may also want to try `google_atd` version of an image as it could provide better performance when running the emulator.

**Note**: All available system images can be retrieved with `sdkmanager --list`.

To create an emulator (or _Android Virtual Device_, _AVD_), there is a handy tool `avdmanager`. For example, to create a _Pixel 5_ emulator with previously downloaded _x86_ system image:

`avdmanager create avd --abi google_apis/x86_64 --package "system-images;android-33;google_apis;x86_64" --device 28 --name "pixel_5"` 

To start emulator:

`emulator @pixel_5`

**Note**: All available devices can be retrieved with `avdmanager list device`.

Note that you need to use `emulator` binary from the _emulator_ directory, not from the _sdkmanager_ binary directory. It may also require to install _SDK_ which could be done with `sdkmanager "platforms;android-33"`, and then setting the `ANDROID_SDK_ROOT` environment variable to downloaded _SDK_ location.

### Building

_CMake_ has built-in _Android_ cross-compilation support since version 3.7, however, until version 3.21 it was not synchronized with _CMake_ toolchains provided by _NDK_. You need to select a proper version of cross-compilation toolchain: either a pre-built one (comes with _NDK_) or a custom standalone one. See [here](https://developer.android.com/ndk/guides/standalone_toolchain.html) how to select the proper toolchain based on the target device.

**Note**: Starting from _NDK_ r19 version, standalone toolchains are considered obsolete. Use either [ndk-build](https://developer.android.com/ndk/guides/ndk-build) or _CMake_ toolchains to compile native code for _Android_.

In order to properly configure project with _CMake_ for _Android_, you must pass appropriate parameters to specify target _ABI_, platform, device, etc. Refer to a detailed [description](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html#cross-compiling-for-android) of _CMake_ cross-compiling options for _Android_. [Here](https://developer.android.com/ndk/guides/cmake.html) is a description of supported architectures, platforms and other parameters you may pass. Please note, that some parameters (in the latter case) are specific only for _CMake_ builds inside _Android Studio_. 

Here is an example of how to configure the library for _x86_ emulator with _API_ level 33 (_Tiramisu_ 13.0):

`cmake -DCMAKE_SYSTEM_NAME=Android -DCMAKE_SYSTEM_VERSION=33 -DCMAKE_ANDROID_ARCH_ABI=x86 -DCMAKE_ANDROID_NDK=<path_to_andorid_ndk_dir> <path_to_library_sources>`

You can switch between _GCC_ and _Clang_ compiler, however, availability depends on the host system. Use `-DCMAKE_ANDROID_NDK_TOOLCHAIN_VERSION=clang` to switch to _Clang_ (you may also specify version using values like `clang<major>.<minor>`). For _GCC_ you just specify a version in format `<major>.<minor>`.

### Testing

Usually, it is not allowed to run custom native binaries on an _Android_ device: you need root privileges. But for emulator it is possible.

Start `adb` utility (it comes with the `platform-tools` package) in a root mode: `adb root`. Use `unroot` parameter to return back to normal user. Once this was done, you can enter a root shell on the device with `adb shell` command. You may put binaries somewhere to `/data/local/tmp` directory on a device with `adb push` command.

### References

* [Official web-page](https://www.android.com) of _Android_.
* [Wikipedia page](https://en.wikipedia.org/wiki/Android_(operating_system)) of _Android_.
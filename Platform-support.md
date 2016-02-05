## OS X
Configurations
* **Version:** El Capitan (x64).
* **Compilers:** GCC 5.2.0 (x64), Apple Clang 7.0.2 (x64).
* **Status:** Compiled (GCC, Apple Clang).
* **Tests:** Passed (GCC, Apple Clang).

_Apple Clang_ compiler comes with _Xcode_, all other required packages can be downloaded (or built) using [MacPorts](https://www.macports.org) or [Homebrew](http://www.brew.sh). But probably you need to build _Boost_ by yourself depending on which compiler was used for compiling packages (usually _Apple Clang_ is used by default). Building _Boost_ on _OS X_ using _GCC_ may be a bit tricky due to Apple's linker differences with GNU's one, perhaps [this tip](http://stackoverflow.com/questions/25346443/how-to-install-boost-with-specified-compiler-say-gcc) or [this one](https://svn.boost.org/trac/boost/ticket/9306) will help you to save a time.

## DragonFlyBSD
Configurations
* **Version:** 4.4.1 (x64).
* **Compilers:** GCC 5.2.1 (x64), Clang 3.7.1 (x64).
* **Status:** Compiled (GCC, Clang).
* **Tests:** Passed (GCC, Clang).

_DragonFlyBSD_ can be downloaded from the official [page](https://www.dragonflybsd.org/download/). After installation it should be configured for package repository. More information about package management is available [here](https://www.dragonflybsd.org/docs/howtos/HowToDPorts/). Repository contains all required packages (_GCC_, _Clang_, _CMake_ and _Boost_). But for _Clang_ you need to build _Boost_ by yourself.

## Solaris
Configurations
* **Version:** 11.3 (x64).
* **Compilers:** GCC 4.8.2 (x86, x64), Oracle Solaris Studio (OSS) 12.4, 12.5 Beta (x86, x64).
* **Status:** Compiled (GCC, OSS).
* **Tests:** Passed (GCC, OSS).

_Solaris 11_ is available for free download from [Oracle](http://www.oracle.com/technetwork/server-storage/solaris11/downloads/index.html). It comes with _GCC_ in base installation, more packages are available from official [repository](http://pkg.oracle.com/solaris/release/en/index.shtml). Use `pkg add <package_name>` to install any package automatically (repository is autoconfigured during the system installation). Follow [download instructions](http://www.oracle.com/technetwork/server-storage/solarisstudio/downloads/index.html) to get the latest version of _OSS_.

There are no _CMake_ and _Boost_ packages in the repository, but they can be built from sources using _GCC_. It seems that _OSS 12.4_ still couldn't be used to build all the _Boost_ libraries in easy way (see [blog post](https://blogs.oracle.com/studiocpp/entry/test) if you want to fight it). Take a note that you should pass to _OSS_ the same flags you have used to compile _Boost_.

By default _GCC_ and _OSS_ compile x86 binaries so you should explicitly pass `-m64` flag to compilers to produce x64 binaries.

**Update.** A new version of _OSS_ 12.5 Beta with improved _Boost_ support has beed released. Just follow the configuration instructions from the above given blog post.

## UnixWare
Configurations
* **Version:** 7.1.4 (x86).
* **Compilers:** GCC 2.95 (x86).
* **Status:** Not compiled.
* **Tests:** Not run.

Currently _UnixWare_ is distributed by _Xinuos_. _UnixWare_ is a closed-source shareware so you must buy a license after a trial period. You can download evaluation version (x86) from the [SCO server](http://www.sco.com/support/update/download/). This ISO is capable to run on _VMware_ (or similar virtualization platform which supports x86). Compiler is not included in base distribution and can be downloaded with the other software packages from the [Skunkware](ftp://ftp2.sco.com/pub/skunkware/uw7/Packages/) repository. I would also recommend you to install at least _bash_, _tar_, _gzip_ and _openssh_ packages to make life a bit easier. Any package (a .pkg file) can be installed using the following command: `pkgadd -d /full/path/to/package all`. _Boost_ library and _CMake_ are not available.

I have failed to build _CMake_ 2.8.x or 3.4.x with _GCC_ 2.95 installed from the _Skunkware_. It also fails to compile a newer version of _GCC_ 3.4.6 for unknown reason (may be _UnixWare_ support was removed from _GCC_ due to [SCO patent battles](https://en.wikipedia.org/wiki/SCO/Linux_controversies)).
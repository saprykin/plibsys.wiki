## Solaris
Configurations
* Version: **11.3 (x64)**. 
* Compilers: **GCC 4.8.2 (x86, x64)**, **Oracle Solaris Studio (OSS) 12.4 (x86, x64)**.
* Status: **Compiled (GCC, OSS)**.
* Tests: **Passed (GCC)**.

_Solaris 11_ is available for free download from [Oracle](http://www.oracle.com/technetwork/server-storage/solaris11/downloads/index.html). It comes with _GCC_ in base installation, more packages are available from official [repository](http://pkg.oracle.com/solaris/release/en/index.shtml). Use `pkg add <package_name>` to install any automatically (repository is autoconfigured during the installation). Follow [download instructions](http://www.oracle.com/technetwork/server-storage/solarisstudio/downloads/index.html) to get the latest version of _OSS_.

There no _CMake_ and _Boost_ packages in repository, but they can be built from sources using _GCC_. It seems that _OSS 12.4_ still couldn't be used to build the _Boost_ libraries (see [blog post](https://blogs.oracle.com/studiocpp/entry/test) if you want to fight it), so unit tests were not compiled and run for _OSS_ compiler.

By default _GCC_ and _OSS_ compile x86 binaries so you should explicitly pass `-m64` flag to compilers to produce x64 binaries.

## UnixWare
Configurations
* Version: **7.1.4 (x86)**. 
* Compilers: **GCC 2.95 (x86)**.
* Status: **Not compiled**.
* Tests: **Not run**.

Currently _UnixWare_ is distributed by _Xinuos_. _UnixWare_ is a closed-source shareware so you must buy a license after a trial period. You can download evaluation version (x86) from the [SCO server](http://www.sco.com/support/update/download/). This ISO is capable to run on _VMware_ (or similar virtualization platform which supports x86). Compiler is not included in base distribution and can be downloaded with the other software packages from the [Skunkware](ftp://ftp2.sco.com/pub/skunkware/uw7/Packages/) repository. I would also recommend you to install at least _bash_, _tar_, _gzip_ and _openssh_ packages to make life a bit easier. Any package (a .pkg file) can be installed using the following command: `pkgadd -d /full/path/to/package all`. _Boost_ library and _CMake_ are not available.

I have failed to build _CMake_ 2.8.x or 3.4.x with _GCC_ 2.95 installed from the _Skunkware_. It also fails to compile a newer version of _GCC_ 3.4.6 for unknown reason (may be _UnixWare_ support was removed from _GCC_ due to [SCO patent battles](https://en.wikipedia.org/wiki/SCO/Linux_controversies)).
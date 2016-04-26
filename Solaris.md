## Solaris
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
11.3 (x64)        | GCC 4.8.2 (x86, x64)     | Compiled | Passed
11.3 (x64)        | OSS 12.4 (x86, x64)      | Compiled | Passed
11.3 (x64)        | OSS 12.5 Beta (x86, x64) | Compiled | Passed
10 1/13 (SPARCv9) | GCC 4.9.2 (m32, m64)     | Compiled | Passed
10 1/13 (SPARCv9) | OSS 12.3 (m32, m64)      | Compiled | Passed

_Solaris 10_ is available for free download from [Oracle](http://www.oracle.com/technetwork/server-storage/solaris10/downloads/index.html).

_Solaris 11_ is available for free download from [Oracle](http://www.oracle.com/technetwork/server-storage/solaris11/downloads/index.html).

Distribution comes with _GCC_ in base installation, more packages are available from official [repository](http://pkg.oracle.com/solaris/release/en/index.shtml). Use `pkg add <package_name>` to install any package automatically (repository is autoconfigured during the system installation). Follow [download instructions](http://www.oracle.com/technetwork/server-storage/solarisstudio/downloads/index.html) to get the latest version of _Oracle Solaris Studio (OSS)_.

There are no _CMake_ and _Boost_ packages in the repository, but they can be built from sources using _GCC_. It seems that _OSS 12.4_ still couldn't be used to build all the _Boost_ libraries in easy way (see [blog post](https://blogs.oracle.com/studiocpp/entry/test) if you want to fight it). Take a note that you should pass to _OSS_ the same flags you have used to compile _Boost_.

**Update.** A new version of _OSS_ 12.5 Beta with improved _Boost_ support has beed released. Just follow the configuration instructions from the above given blog post.

By default _GCC_ and _OSS_ compile x86 binaries so you should explicitly pass `-m64` flag to compilers to produce x64 binaries. On the _SPARC_-based workstation there is the same principle.

### GCC
You should not have any problems compiling with _GCC_.

### OSS
If you are building static tests with _OSS_ compiler pass `-std=c++03` to C++ compiler flags.
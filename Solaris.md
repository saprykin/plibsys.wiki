## Solaris
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
11.3 (x64)        | GCC 3.4.3 (x86, x64) | Compiled | Passed
11.3 (x64)        | GCC 4.9.3 (x86, x64) | Compiled | Passed
11.3 (x64)        | ODS 12.5 (x86, x64)  | Compiled | Passed
10 1/13 (SPARCv9) | GCC 4.9.2 (m32, m64) | Compiled | Passed
10 1/13 (SPARCv9) | OSS 12.3 (m32, m64)  | Compiled | Passed

_Solaris 10_ is available for free download from [Oracle](http://www.oracle.com/technetwork/server-storage/solaris10/downloads/index.html).

_Solaris 11_ is available for free download from [Oracle](http://www.oracle.com/technetwork/server-storage/solaris11/downloads/index.html).

Distribution (usually) comes with _GCC_ in base installation, more packages are available from official [repository](http://pkg.oracle.com/solaris/release/en/index.shtml). Use `pkg add <package_name>` to install any package automatically (repository is autoconfigured during the system installation). Follow [download instructions](http://www.oracle.com/technetwork/server-storage/solarisstudio/downloads/index.html) to get the latest version of _Oracle Developer Studio (ODS)_ (previously named as _Oracle Solaris Studio (OSS)_).

_CMake_ and _Boost_ packages can be built from sources using _GCC_, but check repositories first. It seems that _OSS 12.4_ still couldn't be used to build all the _Boost_ libraries in easy way (see [blog post](https://blogs.oracle.com/studiocpp/entry/test) if you want to fight it). Take a note that you should pass to _OSS_ the same flags you have used to compile _Boost_.

**Update.** A new version of _OSS_ 12.5 Beta with improved _Boost_ support has beed released. Just follow the configuration instructions from the above given blog post.

**Updated.** _Oracle Solaris Studio_ has been renamed to _Oracle Developer Studio_ since the release version of 12.5.

By default _GCC_ and _ODS_ compile _x86_ binaries so you should explicitly pass `-m64` flag to compilers to produce _x64_ binaries. On the _SPARC_-based workstation there is the same principle.

### GCC
You may have to pass proper directory with _GCC_ libraries when running tests or programs. When building static tests it is better to use older versions of _Boost_.

When building _x86_ tests with _GCC_ 3.4.x compiler you may encounter a floating point bug which affects the binary tree test. This bug is similar to [GCC Bug 11040](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=11040). To overcome it, pass `-march=pentium4 -msse2` parameters to a C++ compiler.

### ODS (OSS)
If you are building static tests with _ODS (OSS)_ compiler pass `-std=c++03` to C++ compiler flags.
## Windows
Configuration 1
* **Version:** Windows 7 SP1 (x64).
* **Compilers:** MinGW GCC 5.3.0 (x86, x64), Clang 3.8.0 (x64), Intel XE 2013 (x86, x64), Visual Studio (VS) 2012 (x86, x64), Visual Studio 2015 (x86, x64).
* **Status:** Compiled (MinGW, Clang, Intel, VS2012, VS2015).
* **Tests:** Passed (MinGW, Clang, Intel, VS2012, VS2015).

Configuration 2
* **Version:** Windows XP SP3 (x86).
* **Compilers:** Open Watcom 1.9 (x86), Borland 5.82 (x86), VS2010 (x86).
* **Status:** Compiled (Open Watcom, Borland, VS2010).
* **Tests:** Not run (Open Watcom), Passed (Borland, VS2010).

Regular test builds are run on [AppVeyor](https://ci.appveyor.com/project/saprykin/plib).

If you need _IPv6_ support on _Windows XP_ you must enable it manually using the following command: `netsh int ipv6 install`. Without enabled _IPv6_ all calls related to _IPv6_ addresses and sockets will fail.

[MinGW-W64](http://mingw-w64.org/doku.php) is an advance of the original [MinGW](http://www.mingw.org) project to provide _GCC_ support on _Windows_ including 64-bit API. It has easy-to-use online installer where you can select all required packages. You should have no problems with compilation using _MinGW-W64_.

[MSYS2](https://msys2.github.io) provides _POSIX_ environment to build native _Windows_ binaries. After installing core _MSYS2_ distribution you need to install required _MinGW-W64_ toolchains and utilities: look for `mingw-w64-i686-*` and `mingw-w64-x86_64-*` package prefixes. You need at least _GCC_ and `make` utility which provides `mingw32-make` binary. _CMake_ and _Boost_ are also available for the each of toolchains. You may need to explicitly pass to _CMake_ name of the `make` utility and project generator: `-DCMAKE_MAKE_PROGRAM=mingw32-make -G"Unix Makefiles"`. You can read more about _MSYS2_ in the below section.

_MinGW-W64_ (_GCC_) builds from the _MSYS2_ distribution may have some problems with optimizations which can lead compiled programs to unpredictable crashes. In that case you can try to compile code with `-fno-aggressive-loop-optimizations` flag (introduced in _GCC_ 4.8.0).

**Note.** You must use _MinGW-W64_ shell to build native binaries, do not use _MSYS2_ shell directly.

_Clang_ on _Windows_ is still some sort of an exotic, but the situation is better with the every release. There are three general ways to use _Clang_ on _Windows_:
* Starting from _Visual Studio_ 2015 Update 1 _Microsoft_ offers out-of-the box _Clang_ experience. [Read](https://blogs.msdn.microsoft.com/vcblog/2015/05/01/bringing-clang-to-windows/) about _Clang_ support in _Visual Studio_. You can also [read more](https://blogs.msdn.microsoft.com/vcblog/2015/12/04/clang-with-microsoft-codegen-in-vs-2015-update-1/) about supported features. Actually it is a _Clang_ parser with _Visual Studio_'s code generator and optimizer. This way has problems with _Boost_ compiling (it seems that _Boost_ treats such a compiler as pure _MSVC_).
* Official [Windows builds](http://llvm.org/releases/download.html) of _Clang_ add custom toolsets into _Visual Studio_ (i.e. `LLVM-vs2014`). In the newer versions of _CMake_ you can pass toolset name using `-T` option. This way you can use original _Clang_ compiler for _Visual Studio_ projects. Latest _CMake_ refuses to work with these toolsets.
* _MSYS2_ provides prebuilt packages of the latest _Clang_ versions. Use `pacman` to install it. It is a native _Clang_ compiler and the most easiest and good working path. Though it is working only for _x64_ builds.

If you are going to build _Clang_ by yourself [this manual](http://here-be-braces.com/blog/building-clang-natively-on-windows-mingw) is quite a good starting point.

Using _Visual Studio_ is really easy: run _CMake_, choose required solution generator, run it and open generated solution in _Visual Studio_. If you are building on old _Windows_ versions (i.e. _Windows XP_) you may need to pass `_WIN32_WINNT` and `NTDDI_VERSION` constants to compiler flags to disable unsupported APIs. This is especially important if you are using newer _SDKs_ (i.e. 7.0a). Also take attention that you must define `NTDDI_VERSION` properly or it fails to work: in most cases it should be the same as `_WIN32_WINNT` plus four zeros. I have also encountered situations when _SDK_'s headers were broken, i.e. unsupported APIs were not wrapped with conditional checking for target _Windows_ versions. You can read more about using _Windows_ headers on [MSDN](https://msdn.microsoft.com/ru-ru/library/windows/desktop/aa383745(v=vs.85).aspx).

[Open Watcom](http://www.openwatcom.org) is an open source compiler with cross-compiling support. It is [not officially supported](https://svn.boost.org/trac/boost/ticket/718) by _Boost_ so I'm not able to run tests though the library itself compiles fine.

[Borland C++](https://en.wikipedia.org/wiki/Borland_C%2B%2B) is a compiler developed by [Borland](https://en.wikipedia.org/wiki/Borland) and [CodeGear](https://en.wikipedia.org/wiki/CodeGear). Now it is developed by [Embarcadero](https://en.wikipedia.org/wiki/Embarcadero_Technologies). I do not recommend you to use versions prior 5.7 (_Borland C++ Builder 2006_) because they have brain-damaged socket subsystem implementation which is not fully compatible with _WinSock2_ behavior. Those old versions are not fully supported by _Boost_.

Using _Intel_ C/C++ compiler is straightforward: setup development environment using supplied scripts with appropriate _Visual Studio_ version and target architecture (_Intel_ doesn't supply linker). Run _CMake from the prepared environment and point out path to _Intel_ C/C++ compiler for selected target architecture.

## Cygwin
Configuration
* **Version:** Windows 7 SP1 (x64).
* **Compilers:** GCC 5.3.0 (x86, x64).
* **Status:** Compiled.
* **Tests:** Passed.

[Cygwin](https://cygwin.com/install.html) is some sort of _UNIX_ API emulation under the _Windows_ so you do not need to modify existing UNIX-driven code. It has easy-to-use online installer with all required packages (including _CMake_ and _Boost_). If you need to add more packages after installation re-run the installer again and check required packages.

You need to install _cygrunsrv_ package in order to emulate _IPC_ related API. After package installation run `cygserver-config` to initialize configuration file and then `net start cygserver` or `cygrunsrv -S cygserver`.

## MSYS
Configuration
* **Version:** MSYS2 on Windows 7 SP1 (x64).
* **Compilers:** GCC 5.3.0 (x86, x64).
* **Status:** Compiled.
* **Tests:** Passed.

[MSYS](http://www.mingw.org/wiki/msys) had been started as a _MinGW_ add-on and was forked from the _Cygwin_. Its main goal was to provide _POSIX_ environment to build native _Windows_ binaries, not to run them. [MSYS2](https://msys2.github.io) is a modern version which aims to be as closest to _Cygwin_ current state as possible, plus it offers great package management through the ported `pacman` utility from the _Arch Linux_. More over, _MSYS2_ provides package build infrastructure to maintain them in an updated state. That is _MSYS2_ is a preferable choice.

Please, do not confuse _MSYS_ with _Cygwin_ because they have different goals. You can read more about their differences [here](https://sourceforge.net/p/msys2/wiki/How%20does%20MSYS2%20differ%20from%20Cygwin/).

To read about _MSYS2_ installation and package management refer to [installation manual](https://sourceforge.net/p/msys2/wiki/MSYS2%20installation/).

**Note.** As _MSYS_ is a build environment and it lacks `cygserver` support from the _Cygwin_ there is no mean to use IPC related calls (semaphores, shared memory and buffer). This functionality is not runnable under the _MSYS_.

## GNU/Linux
Configuration 1
* **Version:** Debian 8 (x64).
* **Compilers:** GCC 4.9.2 (x86, x64), Clang 3.4.2 (x86, x64), Intel XE 2016 Update 1 (x64).
* **Status:** Compiled (GCC, Clang, Intel).
* **Tests:** Passed (GCC, Clang, Intel).

Configuration 2
* **Version:** Debian 8.4 (Mac mini (Late 2005) - PPC32be).
* **Compilers:** GCC 4.9.2.
* **Status:** Compiled (GCC).
* **Tests:** Passed (GCC).

Configuration 3
* **Version:** Raspbian 7 (armv6l).
* **Compilers:** GCC 4.6.3.
* **Status:** Compiled (GCC).
* **Tests:** Passed (GCC).

Regular test builds are run on [Travis CI](https://travis-ci.org/saprykin/plib).

There a lot of _GNU/Linux_ distributions all around the world, you can choose whatever you want. _Debian_ is used for test builds thanks to its huge packages database and easy-to-use concept. Please refer to documentation of your distribution to obtain information on how to install or build required software.

[Raspbian](https://www.raspbian.org) is a _Debian_-based _GNU/Linux_ distribution optimized for the _Raspberry Pi_ hardware.

_Intel_ C/C++ compiler is a part of the [Intel Parallel Studio (XE)](https://software.intel.com/en-us/intel-parallel-studio-xe) which is a commercial software. But you may have a possibillity to [get it for free](https://software.intel.com/en-us/qualify-for-free-software), at least for _GNU/Linux_. On some old distributions you may encounter problems with _Parallel Studio (XE)_ installation due to _wget_ security certificates check for _Intel_'s site. To fix it you can edit an installtaion script and pass `--no-check-certificate` option to _wget_ everywhere in the script. You should also setup `LD_LIBRARY_PATH` variable to make _Intel_ libraries avaialble for dynamic linker to run compiled binaries.

To build _x86_ binaries on a _x64_ host (_GCC_ and _Clang_ only, for _Intel_ compiler you need _x86_ _Parallel Studio (XE)_ version separately) you may need to install additional multilib packages. For example on _Debian_ it is called `g++-multilib`. After that you should pass `-m32` option to the compilers.

**Note.** It seems that default _Clang_ 3.5.0 package in _Debian_ repository has a bug with int-char type cast. Use _Clang_ 3.4.2 instead.

## OS X
Configuration 1
* **Version:** El Capitan 10.11.3 (x64).
* **Compilers:** GCC 5.2.0 (x64), Apple Clang 7.0.2 (x64), Intel XE 2016 Update 1 (x64).
* **Status:** Compiled (GCC, Apple Clang, Intel).
* **Tests:** Passed (GCC, Apple Clang, Intel).

Configuration 2
* **Version:** Leopard 10.5.8 (PPC32be).
* **Compilers:** Apple GCC 4.2.1 (PPC32)
* **Status:** Compiled.
* **Tests:** Passed.

Regular test builds are run on [Travis CI](https://travis-ci.org/saprykin/plib).

_Apple Clang_ compiler comes with _Xcode_, all other required packages can be downloaded (or built) using [MacPorts](https://www.macports.org) or [Homebrew](http://www.brew.sh). But probably you need to build _Boost_ by yourself depending on which compiler was used for compiling packages (usually _Apple Clang_ is used by default). Building _Boost_ on _OS X_ using _GCC_ may be a bit tricky due to Apple's linker differences with GNU's one, perhaps [this tip](http://stackoverflow.com/questions/25346443/how-to-install-boost-with-specified-compiler-say-gcc) or [this one](https://svn.boost.org/trac/boost/ticket/9306) will help you to save a time.

On older _OS X_ systems you may have _Apple GCC_ instead of _Apple Clang_, but rules are remain the same.

For _Intel_ C/C++ compiler you need to prepare development environment first. Run command like `source /opt/intel/bin/iccvars.sh intel64` with appropriate target architecture (or you will risk to get license errors and broken compiler). After that you should pass compiler parameters to _CMake_: `-DCMAKE_C_COMPILER=icc -DCMAKE_CXX_COMPILER=icpc`.

Use `DYLD_LIBRARY_PATH` variable instead of `LD_LIBRARY_PATH`.

## FreeBSD
Configuration
* **Version:** 10.1 (x86).
* **Compilers:** GCC 4.8.5 (x86), Clang 3.4.1 (x86).
* **Status:** Compiled (GCC, Clang).
* **Tests:** Passed (GCC, Clang).

Configuration
* **Version:** 10.2 (x64).
* **Compilers:** GCC 4.8.5 (x64), Clang 3.4.1 (x86, x64).
* **Status:** Compiled (GCC, Clang).
* **Tests:** Passed (GCC, Clang).

_FreeBSD_ can be downloaded from the official [page](https://www.freebsd.org/where.html). After installation you can use available binary packages or build ports from source to get required software. Read [more](https://www.freebsd.org/doc/handbook/ports.html) about package management on _FreeBSD_. _GCC_, _Clang_ and _Boost_ are all distributed through the packages.

To compile and run _x86_ software on _x64_ host you need to install _lib32_ package first. You can download archive from the [ftp](ftp://ftp.freebsd.org/pub/FreeBSD/releases/amd64/) and install it manually using `tar -xfp lib32.txz` command. Pass `-m32` flag to compilers for _x86_ target. Latest versions of _FreeBSD_ use _Clang_ as default compiler, so you may need to build your own _GCC_ with x86 target support.

## NetBSD
Configuration
* **Version:** 7.0 (x64).
* **Compilers:** GCC 4.8.4 (x86, x64), Clang 3.6.2 (x86, x64).
* **Status:** Compiled (GCC, Clang).
* **Tests:** Passed (GCC, Clang).

_NetBSD_ can be downloaded from the official [page](https://www.netbsd.org/releases/). After installation you can configure repository for [pkksrc](https://www.netbsd.org/docs/pkgsrc/using.html) with binary and source based packages to get required software. Read [more](https://www.netbsd.org/docs/pkgsrc/) about package management on _NetBSD_. _GCC_, _Clang_ and _Boost_ are all distributed through the packages.

## OpenBSD
Configuration
* **Version:** 5.6 (x64).
* **Compilers:** GCC 4.2.1 (x64), Clang 3.5-trunk (x64).
* **Status:** Compiled (GCC, Clang).
* **Tests:** Passed (GCC, Clang).

_OpenBSD_ can be downloaded from the official [page](http://www.openbsd.org/ftp.html). After installation you should manually configure package repository. Read [more](http://www.openbsd.org/faq/faq15.html) about package management on _OpenBSD_. _GCC_, _Clang_ and _Boost_ are all distributed through the packages.

_OpenBSD_ doesn't support multilib configuration so you coudn't build and run _x86_ binaries on _x64_ machine.

## DragonFlyBSD
Configuration
* **Version:** 4.4.1 (x64).
* **Compilers:** GCC 5.2.1 (x64), Clang 3.7.1 (x64).
* **Status:** Compiled (GCC, Clang).
* **Tests:** Passed (GCC, Clang).

_DragonFlyBSD_ can be downloaded from the official [page](https://www.dragonflybsd.org/download/). After installation it should be configured for package repository. More information about package management is available [here](https://www.dragonflybsd.org/docs/howtos/HowToDPorts/). Repository contains all required packages (_GCC_, _Clang_, _CMake_ and _Boost_). But for _Clang_ you need to build _Boost_ by yourself.

## AIX
Configuration
* **Version:** 7.1 (PPC64be).
* **Compilers:** GCC 4.6.3 (PPC32, PPC64).
* **Status:** Compiled (GCC).
* **Tests:** Passed (GCC).

_AIX_ is a UNIX-like proprietary _IBM_'s operating system. Usually you can get it only with the hardware from _IBM_.

By default _GCC_ compiles PPC32 binaries so you should explicitly pass `-maix64` flag to compiler to produce PPC64 binaries. If you are building a static library you should also pass `-X64` option to the _AIX_ native linker, but for the some reasons _CMake_ puts `CMAKE_STATIC_LINKER_FLAGS` (introduced in 2.8.10) variable in wrong order (it should be passed before `cr` parameters). See [this answer](http://stackoverflow.com/questions/5659225/how-to-set-the-options-for-cmake-ar) to make it work properly.

More information about compiling programs with _GCC_ on _AIX_ can be found in [this article](http://www.ibm.com/developerworks/aix/library/au-gnu.html). Also lot of useful information regarding _AIX_ development is presented in the free book ["Developing and Porting C and C++ Application on AIX"](http://www.redbooks.ibm.com/redbooks/pdfs/sg245674.pdf).

Use `LIBPATH` variable if `LD_LIBRARY_PATH` is not working ([could happen](http://www-01.ibm.com/support/docview.wss?uid=isg3T1015835) on AIX prior 5.3).

## HP-UX
Configuration 1
* **Version:** B.11.31 (IA-64).
* **Compilers:** GCC 4.2.3 (IA-64/32, IA-64).
* **Status:** Compiled.
* **Tests:** Passed.

Configuration 2
* **Version:** B.11.11 (PA-RISC 2.0).
* **Compilers:** GCC 4.2.3 (HPPA2.0-32).
* **Status:** Compiled.
* **Tests:** Passed.

_HP-UX_ is a _Hewlett-Packard_'s (_HP_) enterprise proprietary operating system (UNIX-based). Recent versions run on _Intel_'s _Itanium_ and _HP_'s _PA-RISC 2.0_ architectures. It is not available for download and is only shipped with new hardware or by contracts.

_GCC_ for _IA64_ by default compiles _IA-64/32_ binaries so you should explicitly pass `-mlp64` flag to compiler to produce _IA-64_ binaries.

_GCC_ for _PA-RISC_ couldn't switch between _ABI_'s so you should have two distinct installed targets for HPPA2.0-32 and _HPPA2.0-64_ architectures.

_HP-UX_ has _Adaptive Address Space (AAS)_ technology which affects shared memory exchange between 32-bit and 64-bit processes. Also it seems that due to _AAS_ every single process couldn't attach to the same shared memory segment twice. You can read more about the _AAS_ in an ["Adaptive Address Space"](http://h21007.www2.hp.com/portal/download/files/unprot/Itanium/aas_white_paper.pdf) white papper (PDF).

Use `SHLIB_PATH` variable if `LD_LIBRARY_PATH` is not working.

## Solaris
Configuration 1
* **Version:** 11.3 (x64).
* **Compilers:** GCC 4.8.2 (x86, x64), Oracle Solaris Studio (OSS) 12.4, 12.5 Beta (x86, x64).
* **Status:** Compiled (GCC, OSS).
* **Tests:** Passed (GCC, OSS).

Configuration 2
* **Version:** 10 1/13 (Sun Fire V210 - SPARCv9).
* **Compilers:** GCC 4.9.2 (m32, m64), Oracle Solaris Studio 12.3 (m32, m64).
* **Status:** Compiled (GCC, OSS).
* **Tests:** Passed (GCC, OSS).

_Solaris 10_ is available for free download from [Oracle](http://www.oracle.com/technetwork/server-storage/solaris10/downloads/index.html).

_Solaris 11_ is available for free download from [Oracle](http://www.oracle.com/technetwork/server-storage/solaris11/downloads/index.html).

Distribution comes with _GCC_ in base installation, more packages are available from official [repository](http://pkg.oracle.com/solaris/release/en/index.shtml). Use `pkg add <package_name>` to install any package automatically (repository is autoconfigured during the system installation). Follow [download instructions](http://www.oracle.com/technetwork/server-storage/solarisstudio/downloads/index.html) to get the latest version of _OSS_.

There are no _CMake_ and _Boost_ packages in the repository, but they can be built from sources using _GCC_. It seems that _OSS 12.4_ still couldn't be used to build all the _Boost_ libraries in easy way (see [blog post](https://blogs.oracle.com/studiocpp/entry/test) if you want to fight it). Take a note that you should pass to _OSS_ the same flags you have used to compile _Boost_.

By default _GCC_ and _OSS_ compile x86 binaries so you should explicitly pass `-m64` flag to compilers to produce x64 binaries. On the _SPARC_-based workstation there is the same principle.

**Update.** A new version of _OSS_ 12.5 Beta with improved _Boost_ support has beed released. Just follow the configuration instructions from the above given blog post.

If you are building static tests with OSS compiler pass `-std=c++03` to C++ compiler flags.

## IRIX
Configuration
* **Version:** 6.5.30 (MIPS R14000).
* **Compilers:** GCC 3.3.0 (MIPS n32), MIPSpro 7.4.0 (n32).
* **Status:** Compiled (GCC, MIPSpro).
* **Tests:** Passed (GCC, MIPSpro).

[IRIX](https://en.wikipedia.org/wiki/IRIX) is an operating system developed by [Silicon Graphics](https://en.wikipedia.org/wiki/Silicon_Graphics) for their _MIPS_ powered workstations and servers. Its development is discontinued for the now.

_IRIX_ comes with own commercially available C/C++ compilers named _MIPSpro_. Also lot of the open source software including _GCC_ toolchains is available through the [Nekoware](http://www.nekochan.net/what-is-nekowar.html) repository.

_IRIX_ has three _ABI_ types (from the _ABI_ man page):
* o32: the old 32-bit _ABI_ which was standard on _IRIX_ 5 systems;
* n32: the new high performance 32-bit _ABI_ which was introduced on _IRIX_ 6.2;
* n64: the 64-bit _ABI_ which was introduced on _IRIX_ 6.0 systems.

You should compile all you code using the single _ABI_ type.

_CMake_ is available in the _Nekoware_ repository as well as on the official site in the archive. Bundled version of the _Boost_ compiles without any problems.

You can (almost) safely mix _C_ code compiled with both _GCC_ and _MIPSpro_ as well as link that code with the _C++_ compiled one. But you couldn't mix _C++_ compiled with the both compilers. [Read more](http://www.nekochan.net/wiki/MIPSpro) about _MIPSpro_ compiler and its relation with _GCC_.

The best resource for information about the _IRIX_ is a [Nekochan](http://www.nekochan.net/wiki/Main_Page) with lot of articles and forums.

Additional references:
* [Topics in IRIX Programming](http://menehune.opt.wfu.edu/Kokua/More_SGI/007-2478-008/sgi_html/)
* [Useful IRIX commands](http://www.nekochan.net/wiki/Useful_Irix_Commands)
* [History of IRIX](http://ryan.tliquest.net/sgi/irix_versions.html#Misc)
* [Nekochan](http://www.nekochan.net/wiki/Main_Page)

## QNX Neutrino
Configuration
* **Version:** 6.5.0 (x86).
* **Compilers:** GCC 4.4.2 (x86).
* **Status:** Compiled.
* **Tests:** Passed.

_QNX Neutrino_ is a _BlackBerry_'s real-time proprietary operating system. Version 6 (Neutrino) is claimed to be POSIX-compatible. You can download bootable ISO from the official [download center](http://www.qnx.com/download/). It has evaluation period or you can get free non-commercial license (requires registration at the _QNX_ portal).

_QNX Neutrino_ has _GCC_ and a frontend called _qcc_. They can be installed from bootable ISO (not all bootable ISOs may contain compilers, check before downloading).

You can install binary packages from the _NetBSD_ repository, [read more](http://community.qnx.com/sf/wiki/do/viewPage/projects.pkgsrc/wiki/BinaryPackages) about how to do it. Note that you should use bootstrap _pkgsrc_ archive from the repository root directory directly, because posted on the wiki above differs in version from the repository itself, so it will refuse to install packages.

If you experience problems with certificates while using SSL-encrypted web protocols (i.e. https), you should install `mozilla-rootcerts` package and follow instructions on the screen after installation.

## UnixWare
Configuration
* **Version:** 7.1.4 (x86).
* **Compilers:** GCC 2.95.3 (x86).
* **Status:** Compiled.
* **Tests:** Passed.

Currently _UnixWare_ is distributed by _Xinuos_, developed by _Novell_ and _SCO_. _UnixWare_ is a closed-source shareware so you must buy a license after a trial period. You can download evaluation version (x86) from the [SCO server](http://www.sco.com/support/update/download/). This ISO is capable to run on _VMware_ (or similar virtualization platform which supports x86). Lot of additional software packages are available from the [Skunkware](ftp://ftp2.sco.com/pub/skunkware/uw7/Packages/) repository. I would recommend you to install at least _bash_, _tar_, _gzip_ and _openssh_ packages to make life a bit easier. _Boost_ library and _CMake_ are not available.

Quick tips for the package management:
* To install a package (a .pkg file) use the following command: `pkgadd -d /full/path/to/package all`.
* To remove a package use the following command: `pkgrm <package_name>`.

Generally speaking there are two ways to develop software under the _UnixWare_:
* UnixWare and OpenServer Development Kit (UDK, or UODK): universal C/C++ development system for both _UnixWare_ and _OpenServer_. On older 2.x versions of _UnixWare_ it was also named as _C/C++ Compilation System_ (CCS).
* GNU development tools: well-known _GCC_ compiler and related tools.

_UnixWare_ is shipped with its own optimizing CCS, but it lacks C++ compiler we are also need. The _UDK_ requires license from _SCO_ which can be quite expensive. You should contact _SCO_ (or _Xinuos_ now) or one its reseller to obtain a copy of _UDK_. Thus we have only one free option which is to use the _GCC_. Version 2.95.2 is available in the _Skunkware_ and should be installed.

Please note that it is recommended to use `bash` for building, especially for _GCC_.

First of all, we need _GNU_ assembler and linker because native friends have some bugs and not working as expected.
* Install latest `make` utility package from _Skunkware_ (it should be version 3.79.1).
* Download and unpack _GNU_ [binutils](http://ftp.gnu.org/gnu/binutils/), I have used version 2.14. Build and install it using installed `make` version, the process is fast and straight forward.
* You need to replace native `as` and `ld` utilities: rename them in `/usr/bin` and `/usr/ccs/bin`, then prepend _binutils_ installation binary directory to the `PATH` environment variable.

Now we can prepare working _CMake_. I have picked up version 2.8.12.2 (maybe 3.x branch can be also compiled, I haven't checked). The building process is a bit tricky, so you should carefully follow the steps.
* In system header `/usr/include/unistd.h` comment out `exit()` declaration which has C++ linkage): it would be messed up with C-styled one.
* You need to place proper `/usr/include/elf.h` header file instead of the system one which lacks several structures and definitions. You can take proper file from the [glibc](http://sourceware.org/git/?p=glibc.git;a=blob_plain;f=elf/elf.h).
* Setup _GCC_ environment variables explicitly: set `CC` to `/usr/local/bin/gcc`, `CXX` to `/usr/local/bin/g++`, `CPP` to `/usr/local/bin/cpp`.
* We also need to tell that _GCC_ is _C99_ compliant. Set `CFLAGS` and `CXXFLAGS` environment variables to `-D__STDC__ -D__STDC_VERSION__=199901L`.
* Go to _CMake_ root directory and edit `Modules/Platforms/UnixWare.cmake` file: you need to replace `-K PIC` arguments to `-fPIC` because we will be using _CMake_ with _GCC_, not with bundled C compiler. Also remove `-Wl,-Bexport` linker flag since now we are using _GNU_ linker.
* Run _CMake_ bootstrap process with `./bootstrap` command.
* Now you can compile _CMake_ with `make` command and after that build installation packages with `make package` command.

From now you can use _CMake_ to build working library without _Boost_ tests. To build _Boost_ along with the tests you need at least _GCC_ 2.95.3. Building _GCC_ 2.95.3 is quite easy.
* Install `bison` from _Skunkware_.
* Download and unpack [GCC 2.95.3](https://ftp.gnu.org/gnu/gcc/).
* Set `CFLAGS` and `CXXFLAGS` environment variables to `/usr/local/include/g++-3` because system itself lacks some required headers.
* Configure _GCC_: `./configure --enable-threads=posix --with-gnu-as --with-gnu-ld`. You can also pass required `--prefix`.
* Run building with `make bootstrap` command. Here and below use `make` utility installed from _Skunkware_.
* During the building process you can get errors about some functions redefinitions (like `abs`) in new _GCC_'s headers. Just comment them out (in the building tree) and re-run building.
* Install new _GCC_ with `make install` command.
* Fix `<prefix>/lib/gcc-lib/i686-UnixWare*-sysv5/2.95.3/include/syslimits.h` header: append `LL` suffix to `LLONG_MAX` constant value and `ULL` to `ULLONG_MAX`.

You can use _Boost_ 1.34.1 (use static tests option, I haven't tried to build the whole _Boost_) for the tests. Also pass `-ftemplate-depth-30` to C++ compiler flags.

Additional references:
* [About UDK features](http://www.sco.com/developers/products/udk.html)
* [Skunkware development tools](http://www.sco.com/skunkware/devtools/)
* [Skunkware FAQ](http://www.sco.com/skunkware/faq.html)
* [Skunkware release notes](http://www.sco.com/skunkware/relnotes.html)
* [UnixWare 7 announcement](http://www.informatica.co.cr/unix/research/1998/0310.htm)

## SCO OpenServer 5
Configuration
* **Version:** 5.0.7 (x86).
* **Compilers:** GCC 2.95.3.
* **Status:** Compiled.
* **Tests:** Passed.

Currently _OpenServer_ is distributed by _Xinuos_, developed by _SCO_. _OpenServer_ is a closed-source shareware so you must buy a license after a trial period. You can download evaluation version (x86) from the [SCO server](http://www.sco.com/support/update/download/). This ISO is capable to run on _VMware_ (or similar virtualization platform which supports x86). Lot of additional software packages are available from the [Skunkware](ftp://ftp2.sco.com/pub/skunkware/osr5/) repository. _Boost_ library and _CMake_ are not available.

For package management you can use the same `pkgadd` and `pkgrm` commands as for _UnixWare_, but some software comes in form of media images (files named like _VOL.000.000_ after extracting from a VOLS archive). To install those files:
* Put them into an empty directory (i.e. `/tmp/foobar`).
* Run the `scoadmin software` command and select the menu items _Software->Install New_.
* Select your host and, when prompted for the Media Device, select _Media Images_ (you may need to scroll down the list) and _Continue_.
* When prompted for the _Image Directory_, type in `/tmp/foobar` or whatever is the name of the directory containing the extracted media images.
* Select OK and proceed.

If you need to skip media image prerequisities checking just create an empty file with the same name as the images directory plus _.nocheck_: `touch /tmp/foobar.nocheck`.

To get working _GCC_ 2.95.3:
* Make sure that you have installed the latest Maintenance Pack (MP) for your system (MP5 for _OpenServer_ 5.0.7).
* You may also need to install _gwxlibs_ package on older systems (MP5 already contains it).
* Install _GNU Development Tools_ package. You may need to disable system requirements checking for that package if it fails.
* Install _SCO OpenServer Linker and Application Development Libraries_ package from the boot CD (there is no _GNU_ linker for _OpenServer_ 5 due to lack of the _COFF_ weak symbols implementation).
* Add `/usr/gnu/bin` to your binary search path. Also place `/usr/bin/ar` and `/usr/bin/ranlib` links to `/usr/gnu/bin/gar` and `/usr/gnu/bin/granlib`, respectively.

From now it is better to use _GNU_ `make` utility instead of the native one (if you have it at all).

I have picked up _CMake_ 2.8.12.2 (maybe 3.x branch can be also compiled, I haven't checked). The building process is easy.
* You need to place proper `/usr/include/elf.h` header file instead of the system one which lacks several structures and definitions. You can take proper file from the [glibc](http://sourceware.org/git/?p=glibc.git;a=blob_plain;f=elf/elf.h).
* Setup _GCC_ environment variables explicitly: set `CC` to `/usr/local/bin/gcc`, `CXX` to `/usr/local/bin/g++`, `CPP` to `/usr/local/bin/cpp`.
* We also need to tell that _GCC_ is _C99_ compliant. Set `CFLAGS` and `CXXFLAGS` environment variables to `-D__STDC__ -D__STDC_VERSION__=199901L` (you may only need this for _CMake_ versions lower than 2.8.12.2).
* Run _CMake_ bootstrap process with `./bootstrap` command.
* Now you can compile _CMake_ with `make` command and after that build installation packages with `make package` command.

Before moving next compile and install _FSU Pthreads_ 3.14. You must compile it with _GCC_ as you cannot mix object files from different compilers.
* Make sure that `-DMALLOC` is appended to `CFLAGS` variable in _Makefile_ of `src` sub-directory. If not add it manually.
* Run building with `make` command. Comment out any redefined structures in library's headers.
* Install library with `make install` command.
* **Note.** Do not run `configure` script because _Makefile_ is tuned for _OpenServer_ 5 and you will lose all required changes.

Now you are ready to build the library. Make sure that _libmalloc.a_ in `/usr/lib` will be found first by the linker.

You can use _Boost_ 1.34.1 (use static tests option, I haven't tried to build the whole _Boost_) for the tests. Also pass `-ftemplate-depth-30` to C++ compiler flags.

Additional references:
* [Latest updates](ftp://ftp.sco.com/pub/openserver5/507/)
* [C and C++ compilers](http://osr507doc.sco.com/en/DevSysoview/Ccompil.html)
* [About UDK features](http://www.sco.com/developers/products/udk.html)
* [Skunkware development tools](http://www.sco.com/skunkware/devtools/)
* [Skunkware FAQ](http://www.sco.com/skunkware/faq.html)
* [Skunkware release notes](http://www.sco.com/skunkware/relnotes.html)
* [Supplement CD 5](ftp://ftp.sco.com/pub/openserver5/507/iso/osr507suppcd5/)
* [GNU development tools](ftp://ftp.sco.com/pub/openserver5/507/opensrc/gnutools-5.0.7Kj/)
* [FSU Pthreads](ftp://ftp2.sco.com/pub/skunkware/osr5/libraries/pthreads/)

## OpenVMS/VAX
Configuration
* **Version:** 7.3 (VAXserver 3900).
* **Compilers:** Compaq C 6.4.
* **Status:** Not compiled.
* **Tests:** Not run.

_OpenVMS/VAX_ is a proprietary operating system distributed by _HP_. According to numerous discussions regarding _CMake_ on _OpenVMS_ for now there was no success in bootstrapping _CMake_ on this system. _VAXserver_ 3900 is a 32-bit machine.

[Here](http://saf.bio.caltech.edu/vms_beginners_faq.html#PROC16) is a good FAQ to start working with _OpenVMS_ system.

## OpenVMS/Alpha
Configuration
* **Version:** 7.3 (AlphaServer ES40).
* **Compilers:** Compaq C 6.5.
* **Status:** Not compiled.
* **Tests:** Not run.

The same thing as with _OpenVMS/VAX_. AlphaServer ES40 is a 64-bit machine.
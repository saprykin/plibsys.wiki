### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
4.52 (Warp) | GCC 4.7.3 | Compiled | 27/28

### About

_OS/2_ is a proprietary operating system developed by _Microsoft_ and _IBM_, first released in 1987. Originally it was intended as a protected mode successor of [PC DOS](https://en.wikipedia.org/wiki/IBM_PC_DOS). First versions were 16-bit, but later _IBM_ released 32-bit versions starting from 1992. It also has compatibility with _DOS_ and _Windows_ 3.x applications. _OS/2_ has its own graphical system called _Presentation Manager_. It has being sold under the name of [eComStation](https://en.wikipedia.org/wiki/EComStation) since _IBM_ discontinued its support. Also [Arca Noae](https://www.arcanoae.com) is going to present its own version of _OS/2_ with lot of improvements under the name of _Blue Lion_.

### Installation

Latest official release is 4.52, though _eComStation_ should be also fully compatible. _OS/2_ can be easily installed on a virtual machine, but you should keep in mind several things:
* Use _IDE_ hard drives and _CD-ROM_ for better compatibility.
* It may have installation problems on _HDD_ with a size greater than 2-3 GB, so try to reduce it in case of any problems.
* Just use floppy images supplied with installation box (usually 3 of them) to launch the installation process.
* During the setup it may hang up on _LAN_ configuration. You can reboot it and launch the _LAN_ installation manually from the programs menu.

To simplify software installation you can use _Arca Noae_'s [package manager](https://www.arcanoae.com/wiki/anpm/) which provides lot of open-source software out of the box. Just follow the instructions.

To build the library (as well as most of other available software) you need a _UNIX_-like environment, including `bash` shell, `make` utility and others. The best and easiest way to get them is to use the above mentioned package manager. Here is a list of packages you need first:
* bash
* gcc
* kbuild-make
* libc-devel
* os2tk45

Use Paul Smedley's [ports](http://os2ports.smedley.id.au) to get the latest versions of _CMake_ and _GCC_. A great source of software for _OS/2_ was [Hobbes](https://web.archive.org/web/20240415052424/https://hobbes.nmsu.edu/) archive (discontinued). Please note, that _CMake_ is __not capable__ to run compiled tests, so use library's own script.

__Note:__ _OS/2_ lacks support for process-wide names semaphores, thus they are not available across it. Also memory mapping commits all the pages at the moment of allocation.

`os2tk5` packages comes with good documentation of _API_ available in the system in the form of .INF files, which can be viewed with `VIEW.EXE` utility. 

### GCC
There are two ways of using _GCC_:
* [EMX](https://en.wikipedia.org/wiki/EMX_(programming_environment)) environment with old _GCC_ 2.x.
* [kLIBC](http://trac.netlabs.org/libc/wiki) runtime library which provides _POSIX_ compatibility layer, and _GCC_ (including the latest 6.x versions) on top of it.

The first one is outdated, but some parts of it are still used for development. The best option is the _kLIBC_ runtime library which makes porting also easier.

After installing _GCC_ from any source, you need to be sure that it is configured correctly. To do that, add several environment variables in `C:\CONFIG.SYS` file (restart is required after changing it):
* Add path to your compiler binary to the `PATH` variable, i.e. `c:/usr/local473/bin`.
* Add _GCC_ prefix path to the `PATH` variable, i.e. `c:/usr/local473/libexec/gcc/i386-pc-os2-emx/4.7.3`.
* Set `MAKESHELL` to `c:\usr\bin\bash.exe` (or where it is).

_GCC_ on _OS/2_ can generate object files in two different object formats (controlled by `-Zomf` flag when compiling): _a.out_ and _OMF_. _a.out_ can be converted to _OMF_ using `emxomf.exe` tool, but not vice versa. _OS/2_ executes _OMF_ binaries. One of the drawbacks of the _a.out_ format is that there are no debuggers to understand its debug symbols (except ancient port of `gdb` for _EMX_). After compiling binary objects one of the two main linkers is invoked (controlled by `-Zomf` flag when linking): _GNU_ `ld` (comes from `binutils`) or `emxomfld.exe`. The former only supports _a.out_ format, the latter supports only _OMF_ format (but can make automatic conversion from the `a.out` format). `emxomfld.exe` also uses one of the third-party linkers (i.e. _Watcom_, _IBM_), which you need to define.

For example, to use _Watcom_ linker, define the following environment variables:
* Set `EMXOMFLD_TYPE` to `WLINK`.
* Set `EMXOMFLD_LINKER` to `wl.exe` (should be in your `PATH`).

If you are going to use _Watcom_ linker with _GCC_, also install additional packages:
* gcc-wlink
* watcom-wlink-hll

Description of other linkers are available [here](https://trac.netlabs.org/libc/wiki/kOptions). But be noted, that _CMake_ uses _GCC_ with _OMF_ object type for compiled binaries.

To run _CMake_ correctly, you need to specify full paths to compilers, as well as paths to _kLIBC_ headers and libraries: `-DCMAKE_C_COMPILER=/usr/local473/bin/gcc.exe -DCMAKE_CXX_COMPILER=/usr/local473/bin/g++.exe -DCMAKE_C_FLAGS="-I/usr/include -L/usr/lib" -DCMAKE_CXX_FLAGS="-I/usr/include -L/usr/lib"`.

To run tests, use a separate script from the `scripts` directory as _CMake_ is not able to run compiled tests (due to internal errors).

You need at least _OS/2 Warp_ version which has _TLS_ support.

### References
* [EDM2](http://www.edm2.com/index.php/Main_Page) is one of the best source of information for _OS/2_.
* [Installation guide](http://www.cogito-ergo-sum.org/index.php/en/operation-systems/95-vpc-os2-warp-4-install-en) for VirtualBox
* [FixPacks](http://www.altsan.org/os2/fixpaks/index.html) information
* [GCC options](https://trac.netlabs.org/libc/wiki/kOptions) specific for _OS/2_
* [make](https://trac.netlabs.org/kbuild/wiki/kmk) options on _OS/2_
* [Utilities](https://www.altsan.org/os2/utils/) and some other software for _OS/2_
* [Memory management](https://web.archive.org/web/20060924232225/http://www.laser.ru/evgen/articles/ARTofOS2/aos2p_2.html#m1) specifics
* [IBM OS/2 Developer's Toolkit 4.5](https://github.com/bitwiseworks/os2tk45)
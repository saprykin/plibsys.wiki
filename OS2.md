## OS/2
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
4.52 (Warp) | GCC 4.7.3 | Compiled | 26/27

_OS/2_ is a proprietary operating system developed by _Microsoft_ and _IBM_, first released in 1987. Originally it was intended as a protected mode successor of [PC DOS](https://en.wikipedia.org/wiki/IBM_PC_DOS). First versions were 16-bit, but later _IBM_ released 32-bit versions starting from 1992. It also has compatibility with _DOS_ and _Windows_ 3.x applications. _OS/2_ has its own graphical system called _Presentation Manager_. It has being sold under the name of [eComStation](https://en.wikipedia.org/wiki/EComStation) since _IBM_ discontinued its support. Also [Arca Noae](https://www.arcanoae.com) is going to present its own version of _OS/2_ with lot of improvements under the name of _Blue Lion_.

Latest official release is 4.52, though _eComStation_ should be also fully compatible. _OS/2_ can be easily installed on a virtual machine, but you should keep in mind several things:
* Use _IDE_ hard drives and _CD-ROM_ for better compatibility.
* It may have installation problems on _HDD_ with a size greater than 2-3 GB, so try to reduce it in case of any problems.
* Just use floppy images supplied with installation box (usually 3 of them) to launch the installation process.
* During the setup it may hang up on _LAN_ configuration. You can reboot it and launch the _LAN_ installation manually from the programs menu.

To simplify software installation you can use _Arca Noae_'s [package manager](https://www.arcanoae.com/wiki/anpm/) which provides lot of open-source software out of the box. Just follow the instructions.

To build the library (as well as most of other available software) you need a _UNIX_-like environment, including `bash` shell, `make` utility and others. The best and easiest way to get them is to use the above mentioned package manager. Here is a list of packages you need first:
* bash
* gcc
* gcc-wlink
* kbuild-make
* libc-devel
* os2tk45
* watcom-wlink-hll

Use Paul Smedley's [ports](http://os2ports.smedley.id.au) to get the latest versions of _CMake_ and _GCC_. A great source of software for _OS/2_ is [Hobbes](http://hobbes.nmsu.edu) archive, also. Please note, that _CMake_ is __not capable__ to run compiled tests, so use library's own script.

_OS/2_ lacks support for process-wide names semaphores, thus it doesn't available across it.

### GCC
Modern _GCC_ uses parts of old [EMX](https://en.wikipedia.org/wiki/EMX_(programming_environment)) environment and [kLIBC](http://trac.netlabs.org/libc/wiki) library. You can also find _GCC_ 2.x from the old _EMX_ environment, but it is not recommended to use it.

After installing _GCC_ from any source, you need to be sure that it is configured correctly. To do that, add several environment variables in `C:\CONFIG.SYS` file (restart is required after changing it):
* Add path to your compiler binary to the `PATH` variable, i.e. `c:/usr/local473/bin`.
* Add _GCC_ prefix path to the `PATH` variable, i.e. `c:/usr/local473/libexec/gcc/i386-pc-os2-emx/4.7.3`.
* Set `MAKESHELL` to `c:\usr\bin\bash.exe` (or where it is).
* Set `EMXOMFLD_TYPE` to `WLINK`.
* Set `EMXOMFLD_LINKER` to `wl.exe` (should be in your `PATH`).

This suggests you to use _Watcom_ linker, but you can also use another one, see a link for _GCC_ options below.

To run _CMake_ correctly, you need to specify full paths to compilers, as well as paths to _kLIBC_ headers and libraries: `-DCMAKE_C_COMPILER=/usr/local473/bin/gcc.exe -DCMAKE_CXX_COMPILER=/usr/local473/bin/g++.exe -DCMAKE_C_FLAGS="-I/usr/include -L/usr/lib" -DCMAKE_CXX_FLAGS="-I/usr/include -L/usr/lib"`.

Use bundled _Boost_ 1.34 to compile tests.

### References
* [EDM2](http://www.edm2.com/index.php/Main_Page) is one of the best source of information for _OS/2_.
* [Installation guide](http://www.cogito-ergo-sum.org/index.php/en/operation-systems/95-vpc-os2-warp-4-install-en) for VirtualBox
* [FixPacks](http://www.altsan.org/os2/fixpaks/index.html) information
* [GCC options](https://trac.netlabs.org/libc/wiki/kOptions) specific for _OS/2_
* [make](https://trac.netlabs.org/kbuild/wiki/kmk) options on _OS/2_
* [Utilities](http://www.altsan.org/os2/utils/) and some other software for _OS/2_
* [Memory management](http://www.laser.ru/evgen/articles/ARTofOS2/aos2p_2.html#m1) specifics
* [IBM OS/2 Developer's Toolkit 4.5](https://github.com/bitwiseworks/os2tk45)
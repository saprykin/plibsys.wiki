## UnixWare
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
7.1.4 (x86) | GCC 2.95.3 (x86) | Compiled | Passed

### About

Currently _UnixWare_ is distributed by _Xinuos_, developed by _Novell_ and _SCO_. _UnixWare_ is a closed-source shareware so you must buy a license after a trial period. You can download evaluation version (x86) from the [SCO server](http://www.sco.com/support/update/download/). This ISO is capable to run on _VMware_ (or similar virtualization platform which supports x86). Lot of additional software packages are available from the [Skunkware](ftp://ftp2.sco.com/pub/skunkware/uw7/Packages/) repository. I would recommend you to install at least _bash_, _tar_, _gzip_ and _openssh_ packages to make life a bit easier. _CMake_ is not available there. Many open-source packages are also available on _CD_#6 from the distribution set.

### Installation

Quick tips for the package management:
* To install a package (a .pkg file) use the following command: `pkgadd -d /full/path/to/package all`.
* To remove a package use the following command: `pkgrm <package_name>`.

Generally speaking there are two ways to develop software under the _UnixWare_:
* UnixWare and OpenServer Development Kit (UDK, or UODK): universal C/C++ development system for both _UnixWare_ and _OpenServer_. On older 2.x versions of _UnixWare_ it was also named as _C/C++ Compilation System_ (CCS).
* GNU development tools: well-known _GCC_ compiler and related tools.

_UnixWare_ is shipped with its own optimizing CCS, but it lacks C++ compiler we are also need. The _UDK_ requires license from _SCO_ which can be quite expensive. You should contact _SCO_ (or _Xinuos_ now) or one its reseller to obtain a copy of _UDK_, unless you have _CD_#5 from the original distribution set. Thus, we have only one free option which is to use the _GCC_. Version 2.95.2 is available in the _Skunkware_ and should be installed.

Please note that it is recommended to use `bash` for building, especially for _GCC_.

First of all, we need _GNU_ assembler and linker because native friends have some bugs and not working as expected.
* Install latest `make` utility package from _Skunkware_ (it should be version 3.79.1).
* Download and unpack _GNU_ [binutils](http://ftp.gnu.org/gnu/binutils/), I have used version 2.14. Build and install it using installed `make` version, the process is fast and straight forward.
* You need to replace native `as` and `ld` utilities: rename them in `/usr/bin` and `/usr/ccs/bin`, then prepend _binutils_ installation binary directory to the `PATH` environment variable.

### QEMU

_UnixWare_ can be run in _QEMU_, however it requires some special treatment. First, _HDD_ and _CD-ROM_ devices shall be attached to _SCSI_ bus, otherwise system hangs. Second, _USB_ support shall be disabled, otherwise keyboard may not work properly. Third, a fairly old chipset emulation is required, for example i440FX with PIIX to make it working. Finally, `e1000` network driver shall be selected as others are not quite supported.

To setup the networking stack, you need to make sure that packages like `nd`, `nics` and `netmgt` are installed in _SCO Admin_ tool from distribution _CD_#2. After that, a network adapter can be added and configured. There maybe some issues when _DHCP_ is enabled, for example the system may hang on graphical login; in that case, using manual _IP_ address configuration helps.

_SSH_ server can be installed through _openssh_ package from the same _CD_. However, as it runs outdated stack, one may need to specify explicitly some _SSH_ parameters to connect from outside. For example, the following lines can be put into `~/.ssh/config` on the host machine to allow using insecure cryptographic algorithms:
```
Host xxx.xxx.xxx.xxx
    KexAlgorithms +diffie-hellman-group1-sha1
    Ciphers aes128-cbc,3des-cbc,aes192-cbc,aes256-cbc
    User <username>
    PubkeyAcceptedAlgorithms +ssh-rsa
    HostkeyAlgorithms +ssh-rsa
```
When connecting from the host, additional parameter like `-oKexAlgorithms=+diffie-hellman-group1-sha1` shall be added to _SSH_ command.

Alternatively, one can pass all arguments to `ssh` or `scp` command: `-oKexAlgorithms=+diffie-hellman-group1-sha1 -oHostKeyAlgorithms=+ssh-dss -c aes128-cbc`.

### Building CMake

Now we can prepare working _CMake_. I have picked up version 2.8.12.2 (maybe 3.x branch can be also compiled, I haven't checked). The building process is a bit tricky, so you should carefully follow the steps.
* In system header `/usr/include/unistd.h` comment out `exit()` declaration which has C++ linkage): it would be messed up with C-styled one.
* You need to place proper `/usr/include/elf.h` header file instead of the system one which lacks several structures and definitions. You can take proper file from the [glibc](http://sourceware.org/git/?p=glibc.git;a=blob_plain;f=elf/elf.h).
* Setup _GCC_ environment variables explicitly: set `CC` to `/usr/local/bin/gcc`, `CXX` to `/usr/local/bin/g++`, `CPP` to `/usr/local/bin/cpp`.
* We also need to tell that _GCC_ is _C99_ compliant. Set `CFLAGS` and `CXXFLAGS` environment variables to `-D__STDC__ -D__STDC_VERSION__=199901L`.
* Go to _CMake_ root directory and edit `Modules/Platforms/UnixWare.cmake` file: you need to replace `-K PIC` arguments to `-fPIC` because we will be using _CMake_ with _GCC_, not with bundled C compiler. Also remove `-Wl,-Bexport` linker flag since now we are using _GNU_ linker.
* Run _CMake_ bootstrap process with `./bootstrap` command.
* Now you can compile _CMake_ with `make` command and after that build installation packages with `make package` command.

### Building

From now you can use _CMake_ to build working library. You can also build _GCC_ 2.95.3 version, it is quite easy.
* Install `bison` from _Skunkware_.
* Download and unpack [GCC 2.95.3](https://ftp.gnu.org/gnu/gcc/).
* Set `CFLAGS` and `CXXFLAGS` environment variables to `/usr/local/include/g++-3` because system itself lacks some required headers.
* Configure _GCC_: `./configure --enable-threads=posix --with-gnu-as --with-gnu-ld`. You can also pass required `--prefix`.
* Run building with `make bootstrap` command. Here and below use `make` utility installed from _Skunkware_.
* During the building process you can get errors about some functions redefinitions (like `abs`) in new _GCC_'s headers. Just comment them out (in the building tree) and re-run building.
* Install new _GCC_ with `make install` command.
* Fix `<prefix>/lib/gcc-lib/i686-UnixWare*-sysv5/2.95.3/include/syslimits.h` header: append `LL` suffix to `LLONG_MAX` constant value and `ULL` to `ULLONG_MAX`.

### Additional references
* [About UDK features](http://www.sco.com/developers/products/udk.html)
* [Skunkware development tools](http://www.sco.com/skunkware/devtools/)
* [Skunkware FAQ](http://www.sco.com/skunkware/faq.html)
* [Skunkware release notes](http://www.sco.com/skunkware/relnotes.html)
* [UnixWare 7 announcement (Wayback Machine)](https://web.archive.org/web/20160803004235/http://www.informatica.co.cr/unix/research/1998/0310.htm)
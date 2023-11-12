### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
5.0.7 (x86) | GCC 2.95.3 | Compiled | Passed

### About

Currently _OpenServer_ is distributed by _Xinuos_, developed by _SCO_. _OpenServer_ is a closed-source shareware so you must buy a license after a trial period. You can download evaluation version (x86) from the [SCO server](http://www.sco.com/support/update/download/). This ISO is capable to run on _VMware_ (or similar virtualization platform which supports x86). Lot of additional software packages are available from the [Skunkware](ftp://ftp2.sco.com/pub/skunkware/osr5/) repository, but _CMake_ is not available.

### Installation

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

On some systems, default limits on the maximum size of shared memory segments can be set too low, like 512 KB. To pass the tests, at least 1 MB is required. To change the limits:
```
cd /etc/conf/cf.d
./configure SHMMAX=<value_in_bytes>
./link_unix
```
You can also check current limits using `./configure -y SHMMAX` command. Reboot the system to make changes into effect.

### QEMU

_OpenServer_ can be run in _QEMU_ taking into account some possible caveats:
* Use standard `pc` machine profile with a single _CPU_ core.
* Disable _USB_ keyboard/mouse inputs and use `pcnet` card for networking.
* Drives shall be attached to _IDE_, and _HDD_ should come before _CD-ROM_.
* During the installation, select Microsoft _PS/2_ mouse. X-server, however, will not be able to handle it proper due to the problems with a wheel. To fix it, add `kbm.wheel=no` to the end of `DEFBOOTSTR` definition in `/etc/default/boot`.
* _DHCP_ does not really work when configured from _GUI_, use `dhcpc -i <interface>` to configure it manually.

An example of _QEMU_ command to run is below:
```
qemu-system-i386 -m 1024 -M pc \
  -drive file=sco.qcow2,id=main_hdd,if=none,format=qcow2,media=disk \
  -device ide-hd,bus=ide.0,drive=main_hdd,bootindex=0 \
  -drive if=none,media=cdrom,id=main_cd,readonly=on \
  -device ide-cd,bus=ide.1,drive=main_cd,bootindex=1 \
  -nic user,model=pcnet,mac=52:54:00:6a:40:f8,hostfwd=tcp::10022-:22
```

**Note**. Do not install MP5 as it makes the system non-bootable due to some problems with disk drivers. To get `bash` or some other packages, use _Skunkware_ directly or find them elsewhere.

### Building CMake

_CMake_ 2.8.12.2 compiles fine, although it might be possible to compile 3.x branch as well. The building process is easy.
* You need to place proper `/usr/include/elf.h` header file instead of the system one which lacks several structures and definitions. You can take proper file from the [glibc](http://sourceware.org/git/?p=glibc.git;a=blob_plain;f=elf/elf.h).
* Setup _GCC_ environment variables explicitly: set `CC` to `/usr/gnu/bin/gcc`, `CXX` to `/usr/gnu/bin/g++`, `CPP` to `/usr/gnu/bin/cpp`.
* We also need to tell that _GCC_ is _C99_ compliant. Set `CFLAGS` and `CXXFLAGS` environment variables to `-D__STDC__ -D__STDC_VERSION__=199901L` (you may only need this for _CMake_ versions lower than 2.8.12.2).
* Run _CMake_ bootstrap process with `./bootstrap` command.
* Now you can compile _CMake_ with `make` command and after that build installation packages with `make package` command.

### Building FSU Pthreads

Before moving next, compile and install _FSU Pthreads_ 3.14. You must compile it with _GCC_ as you cannot mix object files from different compilers.
* Make sure that `-DMALLOC` is appended to `CFLAGS` variable in _Makefile_ of `src` sub-directory. If not, then add it manually. Also, uncomment building in the `malloc` sub-directory.
* Run building with `make` command. Comment out any redefined structures in library's headers.
* Install library with `make install` command.
* **Note.** Do not run `configure` script because _Makefile_ is tuned for _OpenServer_ 5 and you will lose all required changes.

Now you are ready to build the library. Make sure that _libmalloc.a_ in `/usr/lib` will be found first by the linker.

### Additional references
* [Latest updates](ftp://ftp.sco.com/pub/openserver5/507/)
* [C and C++ compilers](http://osr507doc.sco.com/en/DevSysoview/Ccompil.html)
* [About UDK features](http://www.sco.com/developers/products/udk.html)
* [Skunkware development tools](http://www.sco.com/skunkware/devtools/)
* [Skunkware FAQ](http://www.sco.com/skunkware/faq.html)
* [Skunkware release notes](http://www.sco.com/skunkware/relnotes.html)
* [Supplement CD 5](ftp://ftp.sco.com/pub/openserver5/507/iso/osr507suppcd5/)
* [GNU development tools](ftp://ftp.sco.com/pub/openserver5/507/opensrc/gnutools-5.0.7Kj/)
* [FSU Pthreads](ftp://ftp2.sco.com/pub/skunkware/osr5/libraries/pthreads/)
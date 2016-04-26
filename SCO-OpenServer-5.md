## SCO OpenServer 5
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
5.0.7 (x86) | GCC 2.95.3 | Compiled | Passed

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
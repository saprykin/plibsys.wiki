## UnixWare
* Versions: **7.1.4**. 
* Compilers: **GCC 2.95**.
* Status: **Not compiled**.
* Tests: **Not run**.

Currently _UnixWare_ is distributed by _Xinuos_. _UnixWare_ is a closed-source shareware so you must buy a license after a trial period. You can download evaluation version (x86) from the [SCO server](http://www.sco.com/support/update/download/). This ISO is capable to run on _VMware_ (or similar virtualization platform which supports x86). Compiler is not included in base distribution and can be downloaded with the other software packages from the [Skunkware](ftp://ftp2.sco.com/pub/skunkware/uw7/Packages/) repository. I would also recommend you to install at least _bash_, _tar_, _gzip_ and _openssh_ packages to make life a bit easier. Any package (a .pkg file) can be installed using the following command: `pkgadd -d /full/path/to/package all`. _Boost_ library and _CMake_ are not available.

I have failed to build _CMake_ 2.8.x or 3.4.x with _GCC_ 2.95 installed from the _Skunkware_. It also fails to compile a newer version of _GCC_ 3.4.6 for unknown reason (may be _UnixWare_ support was removed from _GCC_ due to [SCO patent battles](https://en.wikipedia.org/wiki/SCO/Linux_controversies)).
## BeOS
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
6.2 (ZETA) | GCC 2.9 | Compiled | 25/28
6.2 (ZETA) | GCC 3.4.3 | Compiled | 25/28

### About

_BeOS_ is a proprietary 32-bit operating system originally developed by [Be Inc](https://en.wikipedia.org/wiki/Be_Inc.) for _BeBox_ hardware. It was developed to take advantage of multimedia and pervasive multithreading, as well as clean _GUI_ architecture based on _C++_ classes. It has also its own 64-bit journaling file system called [Be File System (BFS)](https://en.wikipedia.org/wiki/Be_File_System).

Last official _BeOS_ version was R5.0.3, but after _Palm_'s acquisition of _Be Inc_ the latest development version of _BeOS_ R5.1 ("Dano") was leaked. One of the main improvements was _BeOS Networking Environment (BONE)_, which brought more complete network stack. After that _BeOS_ was developed by [yellowTAB](https://en.wikipedia.org/wiki/YellowTAB) using R5.1 codebase (not confirmed officially) under the name of _yellowTAB ZETA_ and by [magnussoft](https://en.wikipedia.org/wiki/Magnussoft) under the name of [magnussoft ZETA](https://en.wikipedia.org/wiki/Magnussoft_ZETA). But soon it was discontinued under the uncertainty of legal status and absence of agreement from [ACCESS CO](https://en.wikipedia.org/wiki/Access_(company)) who bought _PalmSource_ with all rights to _BeOS_ itself.

_BeOS_ versions before R5.1 ("Dano") are unsupported due to the poor network stack which even does not have calls like `getsockopt()`, so the best option is to use latest _ZETA_ as the most feature complete version.

### Installation

_BeOS_ installation on modern hardware or as a virtual machine requires some magic, especially for versions before _ZETA_. Below are some tips for installation on a virtual machine:
* Usually _BeOS_ installation _CD_ has 2 separate tracks: first is a copy of a bootable floppy image (_ISO9660_), the second contains installation data (_BFS_). If you are going to burn a _CD_ image onto a real _CD_, make sure you have enabled multitrack burning, and you also need to tell a burner how to split the image in tracks (in most cases it is a _CUE_ file). You can also find _BeOS_ distribution in a form of two separate images (floppy and _CD_), but you can use `bchunk` utility to split a single image. The problem with virtual machines is that they are not able to handle multitrack images, so you need to split it and use a floppy image and a _CD_ image separately.
* Use only _IDE_ bus to connect _HDD_ and _CD-ROM_ devices, _HDD_ drives should be connected first.
* Add first _HDD_ with a size of about 100 MB and leave it as it is.
* Add another _HDD_ (say, several GB) drive. On this step you need another virtual machine (i.e. _Linux_): connect the _HDD_ drive to it and format it in _FAT32_, disconnect and connect the drive to the _BeOS_ machine again. Without preparing the _HDD_ drive you can get in trouble during installation.
* Do not give a virtual machine too much _RAM_, because with more than 768 MB _BeOS_ can get in trouble.
* Do not install boot loader after the system installation - you can always boot from the floppy image.
* To get network card working under _VMware_ you may need to install a driver which could be taken [here](http://www.vi-tech.org/beos.html).
* To set a proper _VGA_ mode take a sample _VESA_ file from `/boot/home/config/settings/kernel/drivers/sample`, edit it by adding desirable mode in the second line: `mode 1024 768 16` (no extra spaces), and put it to the `/boot/home/config/settings/kernel/drivers` directory. If it does not work, you can choose a mode during the boot by hitting _Space_ key.

**Update**. The easiest way to run _ZETA_ in VM is to use _VMware_ with _Windows 2000_ profile, 512 MB of _RAM_ and 8 GB _HDD_, then one can skip magic with hard drives. In that case, just attach two _CD-ROMs_ with boot disk and the installation disk (former must be in the first drive). Everything must be attached to _IDE_ bus. The rest of instructions are valid.

To run _SSH_ server you must allow root login in the config, and then use _baron_ user to login.

_BeOS_ lacks any support for named _IPC_ primitives (semaphore, memory). Because of that, the following modules of the library are disabled:
* Named semaphores.
* Shared memory.
* Shared memory buffer.

_CMake_ 2.8.x (early versions like 2.8.1 without _libarchive_) can be easily built with bundled _GCC_ compiler. Only _curl_ library shipped with _CMake_ may require the adjustment of the path to `socket.h` in `select.c` file.

### QEMU
Older version of _BeOS_ can be run in _QEMU_, and there are [tutorials](https://john-millikin.com/running-beos-5-in-qemu-i386) available. However, using the same approach for newer versions based on the _ZETA_ kernel makes the system hangs during the boot. But, one can first use _VMware_ to install it and then convert the disk image to _QEMU_'s format, to make it possible to run:
```
qemu-system-i386 -m 512 \
  -drive media=cdrom,file=zetaboot.img \
  -drive media=cdrom,file=zetacd.img \
  -drive file=beos_zeta.qcow2 \
  -L pc-bios \
  -device ne2k_pci,netdev=net0 \
  -netdev vmnet-bridged,id=net0,ifname=en0
```
You may also need to disable _IDE DMA_ in the boot options to make it working in _QEMU_.

### GCC
_BeOS_ has ancient version of _GCC_ 2.9 which is capable of compiling library itself and the tests, however special patched versions of _GCC_ compiler are available, usually it is also called as _gnupro_. You can find version 2.95.3 [here](http://www.toyoshima-house.net/ruputer/dev.html) along with the patches, but you can also get version 3.4.3 [here](http://beosports.neoni.net) with patches published on the [mailing list](https://gcc.gnu.org/ml/gcc-patches/2004-12/msg00442.html).

_GCC_ 3.4.3 port (from the link above) was configured to run from `/boot/develop/tools/gnupro`, so you should rename that already existing folder with _GCC_ 2.9 version and put unpacked 3.4.3 version folder under the name `gnupro` instead. You should also pass additional compilation flags with include directories to _CMake_: `-DCMAKE_C_FLAGS="-I/boot/develop/headers -I/boot/develop/headers/posix"`.

### References
* [The BeBook](https://www.haiku-os.org/legacy-docs/bebook/) is the best source for _API_ reference.
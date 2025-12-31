### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
11.4.81 (x64)     | GCC 14.2.0 (x86, x64)   | Compiled | Passed
11.4.81 (x64)     | GCC 7.5.0 (x86, x64)    | Compiled | Passed
11.4.81 (x64)     | Clang 19.1.7 (x86, x64) | Compiled | Passed
11.4.81 (x64)     | ODS 12.6 (x86, x64)     | Compiled | Passed
11.4.74 (SPARCv9) | GCC 14.1.0 (m32, m64)   | Compiled | Passed
11.4.74 (SPARCv9) | Clang 19.1.0 (m32, m64) | Compiled | Passed
11.4.74 (SPARCv9) | ODS 12.6 (m32, m64)     | Compiled | Passed
10 1/13 (SPARCv9) | GCC 5.5.0 (m32, m64)    | Compiled | Passed
10 1/13 (SPARCv9) | OSS 12.6 (m32, m64)     | Compiled | Passed
10 1/13 (SPARCv9) | SunPro 5.9 (m32, m64)   | Compiled | Passed
9 (SPARCv8)       | GCC 4.5.4 (m32)         | Compiled | Passed
9 (SPARCv8)       | SunPro 5.5 (m32)        | Compiled | Passed

### Installation

_Solaris 10_ is available for free download from [Oracle](http://www.oracle.com/technetwork/server-storage/solaris10/downloads/index.html).

_Solaris 11_ is available for free download from [Oracle](http://www.oracle.com/technetwork/server-storage/solaris11/downloads/index.html).

Distribution (usually) comes with _GCC_ in base installation, more packages are available from official [repository](http://pkg.oracle.com/solaris/release/en/index.shtml). Use `pkg install <package_name>` to install any package automatically (repository is autoconfigured during the system installation). Follow [download instructions](http://www.oracle.com/technetwork/server-storage/solarisstudio/downloads/index.html) to get the latest version of _Oracle Developer Studio (ODS)_ (previously named as _Oracle Solaris Studio (OSS)_, or _Sun Studio_, or _Sun WorkShop_, or _Forte Developer_, or _SunPro Compilers_).

_CMake_ can be built from sources using _GCC_, but check repositories first. 

**Updated.** _Oracle Solaris Studio_ has been renamed to _Oracle Developer Studio_ since the release version of 12.5.

By default, older versions of _GCC_ and _ODS_ compile _x86_ binaries so you should explicitly pass `-m64` flag to compilers to produce _x64_ binaries. On the _SPARC_-based workstation there is the same principle.

### QEMU

_Solaris_ 10/11 for _x64_ hardware should work fine with _QEMU_ considering some caveats:
* Use older chipset profile like `pc` with i440FX and PIIX, otherwise the system may not boot.
* Network card should be set to `e1000`.
* Make sure it has enough _RAM_ (like 4GB) and multiple _CPU_ cores (like 2+), otherwise it will be slow.
* Depending on how you plug a virtual machine into host network, you may need to manually request _DHCP_ for a network interface and configure _DNS_. Configuring _DNS_ is not as straightforward as on other systems, refer to `svccfg` manual or other [sources](https://syedarifulbari.wordpress.com/2020/01/30/configuring-dns-in-solaris-11-4-manually/).

Below is an example command to run _Solaris 11_ in _QEMU_:
```
qemu-system-x86_64 -m 4096 -M pc,vmport=off,i8042=off,hpet=off \
  -smp cpus=2,sockets=1,cores=2,threads=1 \
  -accel tcg,tb-size=1024 \
  -global PIIX4_PM.disable_s3=1 \
  -global ICH9-LPC.disable_s3=1 \
  -drive if=none,media=disk,id=hdd_main,file=solaris.qcow2 \
  -device ide-hd,bus=ide.1,drive=hdd_main,bootindex=1 \
  -drive if=none,media=cdrom,id=cd_main,readonly=on \
  -device ide-cd,bus=ide.0,drive=cd_main,bootindex=0 \
  -device virtio-rng-pci \
  -usb \
  -device usb-mouse,bus=usb-bus.0 \
  -device usb-kbd,bus=usb-bus.0 \
  -device nec-usb-xhci,id=usb-controller-0 \
  -nic user,model=e1000,hostfwd=tcp::10022-:22
```

_Solaris_ 10/11 for _SPARCv9_ hardware, in general, are not supported well, and only limited functionality is present. _Solaris_ 9 and older versions, however, should work well with _QEMU_, images are available through [UTM](https://mac.getutm.app/gallery/). Most of required software is available through [tgcware](https://jupiterrise.com/tgcware/) repository, where builds for _Solaris_ 7 shall be used. When using _tgcware_, you need to make sure that proper `PATH` variable is set (e.g., ```export PATH=/usr/tgcware/sparc-sun-solaris2.7/bin:/usr/tgcware/bin:$PATH```), as well as `LD_LIBRARY_PATH` (e.g., ```export LD_LIBRARY_PATH=/usr/tgcware/lib```). These variables must be set before building _CMake_ (versions 2.8.x should work). As _GCC_ from _tgcware_ is built on an older system, its internal headers like `<sys/types.h>` clash with the system headers, hence, re-run header generation: `/usr/tgcware/libexec/gcc/sparc-sun-solaris2.7/4.5.4/install-tools/mkheaders`. As alternative, _Sun Studio_ 8 compiler can be used.

_Solaris 9_ image from _UTM_ can be run in _QEMU_ using the command below:
```
qemu-system-sparc -m 256 -M SS-5 -bios ss5.bin \
  -vga tcx \
  -smp cpus=1,sockets=1,cores=1,threads=1 \
  -accel tcg,tb-size=64 \
  -drive if=none,media=disk,id=main_hdd_0,file=disk-0.qcow2,discard=unmap,detect-zeroes=unmap \
  -device scsi-hd,bus=scsi.0,channel=0,scsi-id=0,drive=main_hdd_0,bootindex=0 \
  -drive if=none,media=disk,id=main_hdd_1,file=disk-1.qcow2,discard=unmap,detect-zeroes=unmap \
  -device scsi-hd,bus=scsi.0,channel=0,scsi-id=1,drive=main_hdd_1,bootindex=1 \
  -drive if=none,media=disk,id=main_hdd_2,file=disk-2.qcow2,discard=unmap,detect-zeroes=unmap \
  -device scsi-hd,bus=scsi.0,channel=0,scsi-id=2,drive=main_hdd_2,bootindex=2 \
  -drive if=none,media=disk,id=main_hdd_3,file=disk-3.qcow2,discard=unmap,detect-zeroes=unmap \
  -device scsi-hd,bus=scsi.0,channel=0,scsi-id=3,drive=main_hdd_3,bootindex=3 \
  -drive if=none,media=disk,id=main_hdd_4,file=disk-4.qcow2,discard=unmap,detect-zeroes=unmap \
  -device scsi-hd,bus=scsi.0,channel=0,scsi-id=4,drive=main_hdd_4,bootindex=4 \
  -drive if=none,media=disk,id=main_hdd_5,file=disk-5.qcow2,discard=unmap,detect-zeroes=unmap \
  -device scsi-hd,bus=scsi.0,channel=0,scsi-id=5,drive=main_hdd_5,bootindex=5 \
  -drive if=none,media=cdrom,id=main_cd,readonly=on \
  -device scsi-cd,bus=scsi.0,channel=0,scsi-id=6,drive=main_cd,bootindex=6 \
  -nic user,model=lance,hostfwd=tcp::10022-:22
```

### GCC
You may have to pass proper directory with _GCC_ libraries when running tests or programs.

When building _x86_ tests with _GCC_ 3.4.x compiler you may encounter a floating point bug which affects the binary tree test. This bug is similar to [GCC Bug 11040](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=11040). To overcome it, pass `-march=pentium4 -msse2` parameters to a C++ compiler.

### ODS (OSS) / Sun Studio
If you are building static tests with _ODS (OSS)_ compiler < 12.6, then pass `-std=c++03` to C++ compiler flags.

### Clang
Last versions of _Solaris_ 11.4 have official _Clang_ added to repositories.
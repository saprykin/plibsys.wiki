### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
4.1 (FE Update 2) | GCC 8.4.0 | Compiled | Passed

### About

_AmigaOS_ is a proprietary operating system initially developed by [Commodore International](https://en.wikipedia.org/wiki/Commodore_International), and first released in 1985, along with the launch of [Amiga 1000](https://en.wikipedia.org/wiki/Amiga_1000) computer. Later the development has beed continued by [Haage & Partner](https://en.wikipedia.org/wiki/Haage_%26_Partner) and [Hyperion Entertainment](http://www.hyperion-entertainment.biz). First versions required _Motorola_ 68000 CPU, but the recent release supports only _PowerPC_ architecture . The system itself is a single-user. It has a windowing system _Intuition_ and a graphical desktop file manager called _Workbench_. Currently _AmigaOS_ is still under development.

### Installation

In general, you need to buy special hardware in order to run _AmigaOS_. Some of the compatible hardware is listed [here](http://www.amigaos.net/content/72/supported-hardware). But there are also some software emulators available:
* [WinUAE](http://www.winuae.net): Windows-based _Amiga_ hardware emulator.
* [WinFellow](https://github.com/petschau/WinFellow): Windows-based _Amiga_ hardware emulator.
* [FS-UAE](https://fs-uae.net): Cross-platform _Amiga_ hardware emulator, supports major host operating systems (_Windows_, _GNU/Linux_, _macOS_).

_FS-UAE_ is a good choice: it's cross-platform, it's free and open-source, it has a nice community.

In order to boot and run _AmigaOS_ even on emulated hardware, you also need to provide a firmware called _ROM_ (or _Kickstart ROM_). These _ROMs_ could be either found somewhere on the Internet or you can purchase them (all) officially with [Amiga Forever](http://www.amigaforever.com) bundle which comes with emulator and a huge collection of original games as well. You also need to select right version of _ROM_ depending on emulated hardware and _AmigaOS_ version. _FS-UAE_ provides some [information](https://fs-uae.net/docs/kickstarts) about _ROMs_ and which versions could be used for better utilization.

Emulator parameters are need to be carefully selected. Here is a working example of configuration file used for _FS-UAE_:
```[fs-uae]
accelerator = cyberstorm-ppc
accelerator_memory = 131072
amiga_model = A4000/OS4
blizzard_scsi_kit = 1
chip_memory = 2048
cpu = 68060
fast_memory = 8192
floppy_drive_speed = 0
graphics_card = picasso-iv-z3
graphics_memory = 131072
hard_drive_0 = AmigaOS4.1-dev.hdf
kickstart_file = Kickstart v3.1 rev 40.70 (1993)(Commodore)(A4000)[h ShapeShifter].rom
network_card = a2065
zorro_iii_memory = 131072
```

Also note that for _FS-UAE_ you need to install _QEMU_ plugin (which is available for download on the web-site) for _PowerPC_ emulation.

First, you need to create a hard drive for the emulator. _FS-UAE_ has a menu option with _HDF_ creator. Use it to create an HDF disk (RDB type). To start the installation from the distribution _CD_, you need to specify both bootable floppy (usually comes with distribution) and _CD_ in the emulator. You may try to use only a _CD_ while apply some configuration tricks (see installation guides). The installation guides are available which cover the installation procedure in details. The one of the best is [this](http://amigax1000.blogspot.ch/2015/03/amigaos-41-fe-classic-on-fs-uae-2529.html). Just follow the steps carefully. [This](http://thomas-rapp.homepage.t-online.de/os41uae/index.html) may be good for _WinUAE_.

After the main installation you can install _AmigaOS_ updates and additional software. A huge collection of pre-compiled software for _AmigaOS_ is available on [OS4Depot](http://os4depot.net/index.php) and [Aminet](http://aminet.net).

### QEMU

_AmigaOS_ can be also run with _QEMU_ using installation media for _Sam460ex_ board:
```
qemu-system-ppc -M sam460ex -m 2048 \
  -rtc base=localtime \
  -drive if=none,id=cd,file="../sam440ex/Sam460InstallCD-53.58.iso",format=raw \
  -device ide-cd,drive=cd,bus=ide.1 \
  -drive if=none,id=hd,file="amiga.img",format=raw \
  -device ide-hd,drive=hd,bus=ide.0 \
  -boot order=c,menu=on \
  -device rtl8139,netdev=mynet0 \
  -netdev user,id=mynet0 \
  -device es1370
```
The installation process is covered in detail in some tutorials ([first](http://zero.eik.bme.hu/~balaton/qemu/amiga/), [second](https://www.youtube.com/watch?v=ilc88nJQ3OM)). Below is a short list of actions to perform during the installation.
<details>
    <summary>Installation instructions for QEMU</summary>

```
Click on “start the hard disk preparation utility and configure your drives and partitions”
Start
Select qemu har qm00001
install
Next to "No A1 booter installed" click install
Select slb_v2
Ok – accept changes
Click on “edit partition and filesystems”
Click on “add partition”
Make the partition the size you want and tick the box “boot priority”
Click “select filesystem / edit details”
Change block size to 512
Change buffers to 30
Maxtransfer = 128kbytes – ide standard
Mask = any memory – 32 bit aligned
Click on “ok accept changes”
Click on “ok accept changes”
Click on “save to disk” (yes, save)
Close media toolbox
Click on “yes reboot now”
When you install format at least DH0 when it asks if you want to format a drive and that should be it.
```
</details>

### Native development

For native development you need to install [SDK](http://www.hyperion-entertainment.biz/index.php?option=com_registration&view=files&parent=30&Itemid=63) first. There could be some [caveats](https://amiga-news.de/en/news/AN-2022-10-00129-EN.html) with the latest _SDK_ versions, read carefully. After that install _CMake_ from _OS4Depot_. Probably you also need to install some dependent packages manually, i.e. _librtmp_, _libcurl_, _libopenssl_. For some reason these packages do not provide proper symbolic links (with versions suffix) to the libraries, thus you need to create manually missing links in `/SObjs` directory. _CMake_ will tell which links exactly are missing.

After that use _CMake_ as regularly to compile the library.

**Update**. It seems that _CMake_ package is outdated as it depends on old libraries and may not work correctly, cross-compilation is a more robust way to develop.

### Cross-compilation

A probably more convenient way to develop software for _AmigaOS_ is cross-compilation. There is a nice [adtools](https://github.com/sba1/adtools) project which provides a convenient way to prepare a _GCC_ cross-compiler for _AmigaOS_. Versions from 4.9.3 to 11.x are available (some of them are experimental). Just follow the steps in the compilation guide provided keeping some caveats in mind:
* Install development packages for `gmp`, `mpfr` and `mpc`, specify their install prefix explicitly in the build `makefile` if required.
* Install a proper version of `lha` from [this repository](https://github.com/jca02266/lha), and either add it to `PATH` or update the `makefile` to use it explicitly.
* Install other missing packages: `texinfo`, `bison`, `flex`.
* On modern systems, you may need to pass `-Wno-error` compilation flag to `binutils`.
* On _Apple M1/M2_ the build may fail due to `gcc` not supporting _ARM_ architecture on _macOS_ properly, refer to [this bugreport](https://dev.haiku-os.org/ticket/17191) to fix it.

**Note**. After compilation of the toolchain, you may need to add link for the `libunix` in the `newlib` library directory, the library itself is located in the `clib2` library directory.

Next, in order to use a supplied toolchain file for _AmigaOS_ cross-compiler, export `AMIGA_ROOT` variable with the path to `root-cross` directory of your cross-compiler (this target directory is assigned by default), i.e.,

`export AMIGA_ROOT=~/Projects/adtools/native-build/root-cross`

After that you can use _CMake_ with one of the toolchain files to configure and build the library:

`cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=../plibsys/platforms/amigaos-gcc/amigaos.cmake ../plibsys `

This command assumes that the build folder is on the same level as directory with source codes.

### References

* [AmigaOS web-site](http://www.amigaos.net) provides all the information about the _OS_ and related activities.
* [AmigaOS Wiki](http://wiki.amigaos.net/wiki/Main_Page) is a good source of information and documentation.
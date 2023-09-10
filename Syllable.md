### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
0.6.7 (x86) | GCC 4.1.2 | Compiled | 25/28

### About

[Syllable](http://web.syllable.org/pages/index.html) is an open source operating system based on the code base of the [AtheOS](https://en.wikipedia.org/wiki/AtheOS). Both are discontinued now. It was designed as an easy to use system with multi processor support and object-oriented _GUI_ environment. One of the recognised features is the native 64-bit journaled file system [AtheOS File System](https://en.wikipedia.org/wiki/AtheOS_File_System). Also it has some influences from [BeOS](https://en.wikipedia.org/wiki/BeOS).

### Installation

_Syllable_ can be downloaded from the official [page](http://web.syllable.org/pages/get-Syllable.html). Do not forget to download and install development files from the same page because without them you will fail to compile anything. You should also [download](http://web.syllable.org/Syllable/downloads.html) and install additional packages (collection packs), at least developer's one. It is better to use _VirtualBox_ (use older network adapter and disable mouse integration) instead of _VMware_ to run it on a virtual machine.

To start an _SSH_ server open the file `/boot/resources/OpenSSH/init/sshd` and uncomment the last line. After that launch that file or reboot the system.

You need to build _CMake_ by your own, but it is pretty straight-forward. Version 2.8.10 should be fine. Before building _CMake_ you need to setup environmental variable: `export DLL_PATH=\@bindir\@/.:\@bindir\@/../lib:\@bindir\@/../src:\@bindir\@/./src:$DLL_PATH`. You should also to do the same thing before running tests.

There are some bugs in the network stack implementation so read socket documentation carefully. Also _Syllable_ lacks of any inter-process semaphore implementation, that's why the following parts of the library are not implemented:
* Named semaphores.
* Shared memory.
* Shared memory buffer.

### QEMU

_Syllable_ runs fine in _QEMU_ using a typical _x86_ configuration:
```
qemu-system-i386 -m 1024 \
  -drive media=cdrom,file=SyllableDesktop-0.6.7.i586.iso \
  -drive file=syllable.img \
  -nic user,model=pcnet
```
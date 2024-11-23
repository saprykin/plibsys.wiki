### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
8.4 (FreeAXP)   | HP C 7.3-009   | Compiled | 25/28
8.4-1H1 (IA-64) | VSI C V7.4-001 | Compiled | 25/28
9.2-2 (x64)     | VSI C V7.5-009 | Compiled | 25/28

### About

_OpenVMS_ is a proprietary operating system originally developed by the _DEC_, continued by _Compaq_ and _HP_. For now it is developed and distributed by [VMS Software](http://www.vmssoftware.com/index.html), which consists of veteran developers from the _DEC_. _OpenVMS_ has several unique features like clustering, integrated database support (see [RMS](https://en.wikipedia.org/wiki/Record_Management_Services)), high security level, multiple programming languages support and more, which makes it still popular among enterprise customers.

### Porting
_OpenVMS_ supports several hardware architectures:
* VAX
* Alpha
* Itanium (IA64)
* X86-64

_VAX_ platform is not supported by the library for several reasons:
* No support for 64-bit integer types.
* Lacks reliable threading support (i.e. kernel threads).
* Quite old compilers.
* Almost zero support: no _POSIX_ calls available for _Alpha_ and _IA64_ versions, barely updated (if any) by _HP_ or _VMS Software_.

One of the major problems to port software on _OpenVMS_ is a different environment which is not a _UNIX_-like. It has its own command-line interpreter called _DIGITAL Command Language (DCL)_ which is completely different from the _bash_. It is possible to install the _bash_ and some other _GNU_ utilities and libraries through the [GNV](https://sourceforge.net/projects/gnv/) which can make your life a bit easier. But it also creates a huge dependence for building software.

According to numerous discussions regarding _CMake_ on _OpenVMS_ for now there was no success in bootstrapping _CMake_ on this system. That's why we have to use our own _DCL_ build script to compile the library and tests.

Though _OpenVMS_ starting from version 8.4 has support for _POSIX_ and _System V_ named semaphores, they are actually [broken](https://groups.google.com/forum/#!topic/comp.os.vms/ySlKal2n51Y), which is an essential thing for several library modules. Because of that, the following modules of the library are broken (but compiled fine):
* Named semaphores.
* Shared memory.
* Shared memory buffer.

### Building
Refer to [build instructions](https://github.com/saprykin/plibsys/tree/master/platforms/vms-general/README.md) for detailed information about building the library on _OpenVMS_.

### Community license
_VMS Software_ provides a community license for the _x86-64_ port, which includes a _VMDK_ image for virtual machines. One should refer to [installation guide](https://docs.vmssoftware.com/vsi-openvms-x86-64-v922-installation-guide/) in order to start using the image. It is important to properly configure a terminal emulator like _Putty_, refer to the tips given in [OpenVMS Boot Manager User Guide](https://docs.vmssoftware.com/docs/vsi-openvms-x86-64-boot-manager-user-guide-921.pdf). When using _VirtualBox_ on _Windows_, make sure do [disable Hyper-V](https://wiki.vmssoftware.com/Windows_host_compatibility_settings_for_OpenVMS_on_x86_VirtualBox_guests) completely if there are any issues with the XSAVE instruction.

## References
* [HoffmanLabs](https://web.archive.org/web/20111025161151/http://labs.hoffmanlabs.com/tracker) is one of the best sources of information about OpenVMS.
* [OpenVMS Hobbyist Portal](https://www.openvmshobbyist.com/) where you can find help and lot of people with _OpenVMS_ experience.
* [comp.os.vms](https://groups.google.com/forum/#!forum/comp.os.vms) group to ask questions and discuss everything related to _OpenVMS_.
* [HoffmanLabs FAQ](https://web.archive.org/web/20220428210058/https://www.hoffmanlabs.com/vmsfaq/) is one of the best and most comprehensive FAQs.
* [Commands FAQ](https://www.antapex.org/vms.txt) is an easy starting point for new _OpenVMS_ users.
* [An OpenVMS Programming FAQ](https://web.archive.org/web/20160527212728/http://vms.pdv-systeme.de/users/martinv/VMS_Programming_FAQ.html)
* [OpenVMS: VAX + AXP + IA64](https://neilrieck.net/links/openvms_resources.html) contains a lot of information about _OpenVMS_ and historical aspects of its development.
* [VMS Software Inc.](https://www.vmssoftware.com)
* [Community license for X86-64](https://vmssoftware.com/community/community-license/)

Also some useful manuals which could be easily found:

* OpenVMS DCL Dictionary.
* OpenVMS User's Manual.
* OpenVMS System Manager's Manual.
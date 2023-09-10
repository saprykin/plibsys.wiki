### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
6.5.30 (MIPS R14000) | GCC 3.3.0 (MIPS n32) | Compiled | Passed
6.5.30 (MIPS R14000) | MIPSpro 7.4.0 (n32)  | Compiled | Passed

### About

[IRIX](https://en.wikipedia.org/wiki/IRIX) is an operating system developed by [Silicon Graphics](https://en.wikipedia.org/wiki/Silicon_Graphics) for their _MIPS_ powered workstations and servers. Its development is discontinued for the now.

### Installation

_IRIX_ comes with own commercially available C/C++ compilers named _MIPSpro_. Also lot of the open source software including _GCC_ toolchains was available through the [Nekoware](https://wiki.irixnet.org/Nekoware) repository, but the project has been shutdown in 2018. Some history of the _Nekochan_ project is available in [Neconomicon](https://gainos.org/~elf/sgi/nekonomicon/). Now, [IRIX Network](https://irixnet.org/) acts as the main development and community hub, where new software builds are becoming available, as well as older archives from _Nekochan_.

_IRIX_ has three _ABI_ types (from the _ABI_ man page):
* o32: the old 32-bit _ABI_ which was standard on _IRIX_ 5 systems;
* n32: the new high performance 32-bit _ABI_ which was introduced on _IRIX_ 6.2;
* n64: the 64-bit _ABI_ which was introduced on _IRIX_ 6.0 systems.

You should compile all you code using the single _ABI_ type.

_CMake_ is available in the _Nekoware_ repository as well as on the official site in the archive. See [more](https://wiki.preterhuman.net/Nekoware) about how to access old archives from the _Nekoware_ repository.

You can (almost) safely mix _C_ code compiled with both _GCC_ and _MIPSpro_ as well as link that code with the _C++_ compiled one. But you cannot mix _C++_ compiled with the both compilers. [Read more](https://wiki.irixnet.org/MIPSPro) about _MIPSpro_ compiler and its relation with _GCC_.

### GCC
You should not have any problems compiling with _GCC_.

### MIPSpro
You should not have any problems compiling with _MIPSpro_.

### Additional references

* [More on SGI/IRIX](https://wiki.preterhuman.net/Category:SGI)
* [IRIX on MAME](https://sgi.neocities.org/)
* [History of IRIX](http://ryan.tliquest.net/sgi/irix_versions.html#Misc)
* [IRIX Network](https://irixnet.org/)

### Support
Currently, there is no access to _IRIX_-powered machine; in case somebody can provide remote access for testing - please, contact.
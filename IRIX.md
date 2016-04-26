## IRIX
Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
6.5.30 (MIPS R14000) | GCC 3.3.0 (MIPS n32) | Compiled | Passed
6.5.30 (MIPS R14000) | MIPSpro 7.4.0 (n32)  | Compiled | Passed

[IRIX](https://en.wikipedia.org/wiki/IRIX) is an operating system developed by [Silicon Graphics](https://en.wikipedia.org/wiki/Silicon_Graphics) for their _MIPS_ powered workstations and servers. Its development is discontinued for the now.

_IRIX_ comes with own commercially available C/C++ compilers named _MIPSpro_. Also lot of the open source software including _GCC_ toolchains is available through the [Nekoware](http://www.nekochan.net/what-is-nekowar.html) repository.

_IRIX_ has three _ABI_ types (from the _ABI_ man page):
* o32: the old 32-bit _ABI_ which was standard on _IRIX_ 5 systems;
* n32: the new high performance 32-bit _ABI_ which was introduced on _IRIX_ 6.2;
* n64: the 64-bit _ABI_ which was introduced on _IRIX_ 6.0 systems.

You should compile all you code using the single _ABI_ type.

_CMake_ is available in the _Nekoware_ repository as well as on the official site in the archive. Bundled version of the _Boost_ compiles without any problems.

You can (almost) safely mix _C_ code compiled with both _GCC_ and _MIPSpro_ as well as link that code with the _C++_ compiled one. But you couldn't mix _C++_ compiled with the both compilers. [Read more](http://www.nekochan.net/wiki/MIPSpro) about _MIPSpro_ compiler and its relation with _GCC_.

The best resource for information about the _IRIX_ is a [Nekochan](http://www.nekochan.net/wiki/Main_Page) with lot of articles and forums.

### GCC
You should not have any problems compiling with _GCC_.

### MIPSpro
You should not have any problems compiling with _MIPSpro_.

### Additional references
* [Topics in IRIX Programming](http://menehune.opt.wfu.edu/Kokua/More_SGI/007-2478-008/sgi_html/)
* [Useful IRIX commands](http://www.nekochan.net/wiki/Useful_Irix_Commands)
* [History of IRIX](http://ryan.tliquest.net/sgi/irix_versions.html#Misc)
* [Nekochan](http://www.nekochan.net/wiki/Main_Page)
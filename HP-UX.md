### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
B.11.31 (IA-64)       | GCC 4.2.3 (IA-64/32, IA-64) | Compiled | Passed
B.11.11 (PA-RISC 2.0) | GCC 4.2.3 (HPPA2.0-32)      | Compiled | Passed

### About

_HP-UX_ is a _Hewlett-Packard_'s (_HP_) enterprise proprietary operating system (UNIX-based). Recent versions run on _Intel_'s _Itanium_ and _HP_'s _PA-RISC 2.0_ architectures. It is not available for download and is only shipped with new hardware or by contracts.

_HP-UX_ has _Adaptive Address Space (AAS)_ technology which affects shared memory exchange between 32-bit and 64-bit processes. Also it seems that due to _AAS_ every single process cannot attach to the same shared memory segment twice. You can read more about the _AAS_ in an ["Adaptive Address Space"](https://support.hpe.com/hpesc/public/docDisplay?cc=us&docId=c02070841&lang=en-us) white paper (PDF).

Use `SHLIB_PATH` variable if `LD_LIBRARY_PATH` is not working.

### GCC
_GCC_ for _IA64_ by default compiles _IA-64/32_ binaries so you should explicitly pass `-mlp64` flag to compiler to produce _IA-64_ binaries.

_GCC_ for _PA-RISC_ couldn't switch between _ABI_'s so you should have two distinct installed targets for HPPA2.0-32 and _HPPA2.0-64_ architectures.

### Support
Currently, there is no access to _HP-UX_-powered machine; in case somebody can provide remote access for testing - please, contact.
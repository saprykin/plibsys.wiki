## HP-UX
Configuration 1
* **Version:** B.11.31 (IA-64).
* **Compilers:** GCC 4.2.3 (IA-64/32, IA-64).
* **Status:** Compiled.
* **Tests:** Passed.

Configuration 2
* **Version:** B.11.11 (PA-RISC 2.0).
* **Compilers:** GCC 4.2.3 (HPPA2.0-32).
* **Status:** Compiled.
* **Tests:** Passed.

_HP-UX_ is a _Hewlett-Packard_'s (_HP_) enterprise proprietary operating system (UNIX-based). Recent versions run on _Intel_'s _Itanium_ and _HP_'s _PA-RISC 2.0_ architectures. It is not available for download and is only shipped with new hardware or by contracts.

_HP-UX_ has _Adaptive Address Space (AAS)_ technology which affects shared memory exchange between 32-bit and 64-bit processes. Also it seems that due to _AAS_ every single process couldn't attach to the same shared memory segment twice. You can read more about the _AAS_ in an ["Adaptive Address Space"](http://h21007.www2.hp.com/portal/download/files/unprot/Itanium/aas_white_paper.pdf) white papper (PDF).

Use `SHLIB_PATH` variable if `LD_LIBRARY_PATH` is not working.

### GCC
_GCC_ for _IA64_ by default compiles _IA-64/32_ binaries so you should explicitly pass `-mlp64` flag to compiler to produce _IA-64_ binaries.

_GCC_ for _PA-RISC_ couldn't switch between _ABI_'s so you should have two distinct installed targets for HPPA2.0-32 and _HPPA2.0-64_ architectures.

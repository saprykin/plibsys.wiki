# Building tests
To build tests you need [_Boost_](http://www.boost.org) libraries. Actually you need only the Unit Test Framework (UTF) library from the full pack. There are two ways to build tests using _Boost_: with dynamic libraries or with single header. In either way _CMake_ will try to automatically find _Boost_ on your system, but in case it fails or if _Boost_ is located in a non-standard place, pass to _CMake_ a `BOOST_ROOT` variable with the path to the _Boost_ directory before configuring the project.

## Dynamic libraries
This way you need to build _Boost_ libraries or install it from the package on a building host. The main advantage is that building process is very fast, but you need libraries to be built before configuring the project. This is the default approach used by the build configuration system.

There is also a separate _bash_ script in `scripts` directory to run compiled tests in case if _CMake_ is not capable to run tests (i.e. on _OS/2_).

## Single header
Sometimes you do not have possibility to build _Boost_ libraries or you have constrained resources on a building host. In that case you can pass to _CMake_ `PLIBSYS_TESTS_STATIC=ON` variable to tell it to use single header variant of the _Boost_ UTF. This way the _Boost_ UTF will be included completely in every test executable, so the compilation process will be rather slow. But as an advantage you do not need _Boost_ anymore after the compilation. Even to run tests.

For a convince a stripped version of _Boost_ 1.60 is shipped with the library. It contains only the necessary files to build static tests. It also already contains a patch to make build possible on _OpenBSD_.

If you are using old compilers (i.e. _GCC_ pre-4.2.x) it is probably better to use the older versions of _Boost_. Stripped _Boost_ 1.34.1 is shipped with the library.

You can read more about using the _Boost_ UTF on the [documentation page](http://www.boost.org/doc/libs/1_60_0/libs/test/doc/html/boost_test/usage_variants.html).
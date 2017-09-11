# Building tests
Building tests is enabled by default. To disable, pass `-DPLIBSYS_TESTS=OFF`. To run tests, use `ctest` command in build directory, or `make test` on UNIX-like systems.

There is also a separate _bash_ script in `scripts` directory to run compiled tests in case if _CMake_ is not capable to run tests (i.e. on _OS/2_).
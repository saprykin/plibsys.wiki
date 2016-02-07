# Building library
[CMake](https://www.cmake.org) build system is used to configure the library for building. You can get more information about _CMake_ in the [documentation](https://cmake.org/cmake/help/latest/).

By default shared and static libraries are built both. You can disable the static build by passing `PLIB_BUILD_STATIC=OFF` variable to _CMake_ while configuring the project.

Use `CMAKE_C_COMPILER` variable to override default C compiler, and `CMAKE_CXX_COMPILER` variable to override default C++ compiler.

Use `CMAKE_C_FLAGS` variable to add specific compilation flags to C compiler, and `CMAKE_CXX_FLAGS` variable for C++ compiler.
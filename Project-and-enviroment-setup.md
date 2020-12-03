# Project
## Structure
The project consists of four subprojects - one main library and three parsers:
* C++ parser
* Python parser
* Java parser
* UAST core - main library and Parsers' API (+ python module wrapper)
## Infrastructure
The project is configured as CMake proj (with five subprojects). It includes unit tests for each subproject and regression tests for all the UAST core. There are also some additional features, as:
* ASAN sanitizer integrated with CMake
* Linting and formatting tools (to be done)
* CI/CD config via GitHub Actions for testing, formatting and linting
# Project and environment setup
## Get started
It is very easy to fully setup the project. For example, the setting up for CLion consists of these steps:
1. Clone repository
2. Open the root folder via the option "Open as CLion project"
3. Wait until CMake load project - you can run tests with default run configuration (Debug)
4. By adding new build & run configuration (File > Settings... > Build, Execution, Deployment > CMake > Add) with

**`-DCMAKE_BUILD_TYPE=ASAN`** 

in cmake options field. Note: if the version of WSL or of Ubunto on WSL is quite old, better use _gold_ linker by adding one more flag

**`-DCMAKE_EXE_LINKER_FLAGS=-fuse-ld=gold`** 
5. It's a good practice, when you are adding new source files to the CMakeList of the project, to do it this way:

Add file to the list in variable `SOURCE_LIB` or `SOURCE_TESTS`, not straightly in add_executable() command.

For example `set(SOURCE_LIB uast.h uast_stub.cpp)` or `set(SOURCE_TESTS test_uast.cpp catch.hpp)`

If you use Windows and want to use ASAN, you would need to install WSL. Here are some links for installation and configuring WSL. **Pay attention to point 2 and 3**, because CMake and C/C++ compiler, which you get with help of **`apt-get`**, can be too old (gcc-7 and CMake 3.8 or later required):
1. [Windows Subsystem for Linux Installation Guide for Windows 10](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
2. [Installing the latest CMake on Ubuntu 18.04](https://graspingtech.com/upgrade-cmake/)
3. [Upgrading С/С++ GCC compiler on Ubuntu](http://www.riccardomariabianchi.com/updating-gcc-on-ubuntu.html)
4. [How to use WSL in CLion](https://www.jetbrains.com/help/clion/how-to-use-wsl-development-environment-in-clion.html)

## Run tests
We decided to use [Catch2](https://github.com/catchorg/Catch2/tree/v2.x) for testing. You can install via conan. For this purpose:
1. [Install conan](https://conan.io/downloads.html), better via pip for linux, and via special installer for Windows
UPD: [better instruction](https://github.com/conan-io/conan)
2. Run `conan install ..` in everfy `cmake-build-*` dirrectory (script intall-for-all-configs.sh) do it for all default configs automatically
That's all. It will download Catch 2

## Run linter
In this project, we are going to use Cpplint. 
Installation instructions for [Windows](https://stackoverflow.com/questions/29111818/how-to-install-cpplint-on-windows) and [Linux](https://pypi.org/project/cpplint/) are attached.
We use the next command to check your code:  
```
install cpplint via pip
cpplint --recursive --exclude=source/catch.hpp --exclude=source/*/test* --exclude=source/test* --filter=-legal/copyright,-build/include_subdir,-whitespace/ending_newline source/* 
```
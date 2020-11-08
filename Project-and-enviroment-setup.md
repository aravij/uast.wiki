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
# Project and enviroment setup
## Get started
It is very easy to fully setup the project. For example, the setting up for CLion consists os this steps:
1. Clone repository
2. Open the root folder via option "Open as CLion project"
3. Wait until CMake load project - you can run tests with default run configuration (Debug)
4. By adding new build & run configuration (File > Settings... > Build, Execution, Deployment > CMake > Add) with

**`-DCMAKE_BUILD_TYPE=ASAN`** 

in cmake options field. Note: if the version of WSL or of Ubunto on WSL is quite old, better use _gold_ linker by adding one more flag

**`-DCMAKE_EXE_LINKER_FLAGS=-fuse-ld=gold`** 

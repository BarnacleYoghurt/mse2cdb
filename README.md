# mse2cdb
Tool for importing cards from Magic Set Editor files into a YGOPro cdb. Can be configured to support various languages and templates via Lua.

## Download
The currently latest builds for Linux and Windows can be found in [release v 0.1.0](https://github.com/BarnacleYoghurt/mse2cdb/releases/tag/v0.1.0). However, some of the scripts in there are outdated, so I recommend replacing the `lua` directory with the version from the repository. 

## How to Build

The build uses CMake and make to generate an executable for Linux or Windows, on Linux or Windows. By default, it will be **statically linked**, allowing the program to be portably used on more or less any system without dependencies. If you prefer a dynamically linked execuable, you can disable this behavior by calling CMake with `-DMSE2DB_STATIC=OFF`.

Irrespective of build and target system, the following libraries must be available *at build time*:
* sqlite3
* lua5.3
* libzip
  * Some libzip packages including the Debian/Ubuntu ones ship without a static library. For a static build on such a system, you have to compile `libzip.a` from source yourself. You can then point the build towards the location of your static library by supplying `LIBZIP_DIR` as a CMake or environment variable.
  * Static libzip may require additional backend libraries (BZip2, LibLZMA, Zstd, bcrypt) to be linked. The CMake configuration will try to find these and print warnings if it cannot, but depending on the specific libzip package you are using the build can still succeed in this case.

Building also requires a reasonably recent C++ compiler to be available; at the very least, any GCC version under 8 is out because it lacks support for `std::filesystem`.

### On Linux, For Linux
Run these commands in the project's parent directory:
```shell
mkdir build
cd build
cmake ..
make
```
This will create the executable `mse2cdb` inside `build`, which can then be run according to the instructions in the "How to Use" section.

### On Windows, For Windows

[MSYS2](https://www.msys2.org/) provides Windows-compatible versions of CMake, as well as all required compilers and libraries. Run the following commands in the MSYS2 UCRT64 terminal to set up everything you need:
```bash
pacman -S mingw-w64-ucrt-x86_64-gcc
pacman -S mingw-w64-ucrt-x86_64-cmake
pacman -S mingw-w64-ucrt-x86_64-make
pacman -S mingw-w64-ucrt-x86_64-sqlite3
pacman -S mingw-w64-ucrt-x86_64-lua
pacman -S mingw-w64-ucrt-x86_64-libzip
pacman -S mingw-w64-ucrt-x86_64-zlib
```

Next, switch the UCRT64 terminal to your project directory - Windows drive letters are mounted as `/c/`, `/d/`, ..., so if you need to get to `C:\Stuff\mse2cdb`, the command would be:
```shell
cd "/c/Stuff/mse2cdb"
```

Once there, simply run:

```shell
mkdir build
cd build
cmake .. -G "MinGW Makefiles"
mingw32-make.exe
```
The generated executable will be `build\mse2cdb.exe`, which you can use from any regular Windows cmd or PowerShell.

### On Linux, For Windows

The build tools needed to create a Windows executable can be acquired by installing `mingw-w64`, and supplied to CMake via the `MinGWToolchain.cmake` included in the repository.

However, because dependencies are a huge pain, you also need to install [vcpkg](https://vcpkg.io), then run the following in the project directory (replace `/path/to/vcpkg/` with where you installed `vcpkg`):
```shell
mkdir build
cd build
cmake .. \
  -DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake \
  -DVCPKG_CHAINLOAD_TOOLCHAIN_FILE=$(pwd)/../MinGWToolchain.cmake \
  -DVCPKG_TARGET_TRIPLET=x64-mingw-static
make
```

This will give you a `mse2cdb.exe` to run on the target Windows system.

### On Windows, For Linux

The recommended way to do this is to just perform a regular Linux -> Linux build in the WSL environment shipped with modern Windows versions.

## How to Use
The program is called from the command line as follows:  
`mse2cdb [-l language] [-t template] msePath cdbPath`

Parameters (see "How to Configure" for more information about the mentioned Lua scripts):

* `-l language`: Specifies the language used on the cards in the MSE file, which influences type, attribute, and archetype recognition. `language` must be the name a subdirectory of `lua/lang` that contains the files `archetypes.lua` and `dict.lua`. If the parameter is omitted, the program attempts to determine the language based on the `set info => language` value of the MSE set file. 
* `-t template`: Specifies the template used by the MSE file, which influences how the various database fields are read. `template` must be the name (without extension) of a .lua file inside the `lua` directory. If the parameter is omitted, the program attempts to determine the language based on the `stylesheet` value of the MSE set file.
* `msePath`: Full path to the .mse-set file from which you want to read cards.
* `cdbPath`: Full path to the .cdb file in which cards should be written. Must already exist and have the standard YGOPro database structure.

## How to Configure
The way data from the MSE file is translated for YGOPro can be freely configured using the various .lua files located in the `lua` directory next to the executable.

Types of configuration files:

* `constant.lua`: Defines the type, attribute, and race constants that are also used in YGOPro scripts to preserve a familiar environment for card developers. In fact, this is literally just copied from YGOPro's own `constant.lua` file.
* `utility.lua`: Defines various helper functions that can be used by template scripts, mostly concerned with string manipulation and non-trivial calculations. Like in YGOPro, these functions can be accessed with `aux.<Function Name>`.
* `lang\<language>\dict.lua`: Defines associative arrays used to translate race, subtype, and attribute name into the corresponding constants. Also defines language-specific strings like the "treated as" clause.
* `lang\<language>\archetypes.lua`: Defines an associative array used to translate archetype names into the corresponding setcodes. Kept in a separate file because this will need to be changed much more frequently than other translations.
* `<template>.lua`: Defines a function for each column in YGOPro's cdb tables. These functions, with the MSE data of a single card as their parameter, are called by the program to generate the values that are written in the corresponding columns for that card.

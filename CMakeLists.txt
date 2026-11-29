cmake_minimum_required(VERSION 3.16)
project(mse2cdb VERSION 0.1.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Default to Release for single-configuration generators when no build type is given.
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type of build.")
    set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS Debug Release RelWithDebInfo MinSizeRel)
endif()

set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} "${CMAKE_SOURCE_DIR}")
set(CMAKE_VERBOSE_MAKEFILE ON)

option(MSE2CDB_STATIC "Link statically to produce a self-contained portable application" ON)

if(MSE2CDB_STATIC)
    set(CMAKE_FIND_LIBRARY_SUFFIXES .a)
endif()
find_package(SQLite3 REQUIRED)
find_package(Lua 5.3 REQUIRED)
find_package(LibZip REQUIRED)
find_package(ZLIB REQUIRED)
find_package(Threads REQUIRED)

# Static libzip may have been built with additional backend dependencies, in which case we need to supply those too.
# For a dynamic build, these references are, well, dynamic.
set(LIBZIP_BACKENDS)
if (MSE2CDB_STATIC)
    macro(try_find_libzip_backend name target)
        find_package(${name} QUIET)
        if (TARGET ${target})
            list(APPEND LIBZIP_BACKENDS ${target})
        else()
            message(WARNING "Could not find ${name}; build may fail if your libzip.a requires it.")
        endif()
    endmacro()

    try_find_libzip_backend(BZip2 BZip2::BZip2)
    try_find_libzip_backend(LibLZMA LibLZMA::LibLZMA)
    try_find_libzip_backend(Zstd zstd::libzstd_static)
    if (WIN32) # native Windows bcrypt
        list(APPEND LIBZIP_BACKENDS bcrypt)
    endif()
endif()

if(NOT TARGET SQLite3::SQLite3) # CMake < 4.3
    add_library(SQLite3::SQLite3 ALIAS SQLite::SQLite3)
endif()

# FindLua does not (yet?) provide an imported target
if(Lua_FOUND AND NOT TARGET Lua::Lua)
    add_library(Lua::Lua INTERFACE IMPORTED)
    set_target_properties(Lua::Lua PROPERTIES
        INTERFACE_INCLUDE_DIRECTORIES "${LUA_INCLUDE_DIR}"
        INTERFACE_LINK_LIBRARIES "${LUA_LIBRARIES}"
    )
endif()

set(MAIN_FILES main.cpp)
set(IO_FILES io/CDBAccess.cpp io/CDBAccess.hpp io/MSEReader.cpp io/MSEReader.hpp io/LuaScriptFinder.cpp io/LuaScriptFinder.hpp)
set(DOMAIN_FILES domain/MSEDataNode.cpp domain/MSEDataNode.hpp domain/CDBCard.hpp)
set(SERVICE_FILES service/LuaCardData.cpp service/LuaCardData.hpp service/LuaMSENodeData.cpp service/LuaMSENodeData.hpp service/LuaConverters.hpp service/LuaConverters.cpp)

add_executable(mse2cdb ${MAIN_FILES} ${IO_FILES} ${DOMAIN_FILES} ${SERVICE_FILES})

target_include_directories(mse2cdb PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})

target_link_libraries(mse2cdb PRIVATE
        SQLite3::SQLite3
        Lua::Lua
        LibZip::LibZip
        ${LIBZIP_BACKENDS}
        ZLIB::ZLIB
        Threads::Threads)

# GCC 8 requires a separate library for std::filesystem.
# Does not make us compatible with GCC 7 because that also needs a different include!
if(CMAKE_CXX_COMPILER_ID STREQUAL "GNU" AND CMAKE_CXX_COMPILER_VERSION VERSION_LESS 9)
    target_link_libraries(mse2cdb PRIVATE stdc++fs)
endif()

if(MSE2CDB_STATIC)
    target_link_options(mse2cdb PRIVATE -static)
elseif(WIN32)
    message(WARNING "MSE2CDB_STATIC is OFF: the Windows executable will require DLLs at runtime.")
endif()

add_custom_command(TARGET mse2cdb POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_directory
                ${CMAKE_CURRENT_SOURCE_DIR}/lua $<TARGET_FILE_DIR:mse2cdb>/lua
        COMMENT "Copying Lua scripts next to the executable")
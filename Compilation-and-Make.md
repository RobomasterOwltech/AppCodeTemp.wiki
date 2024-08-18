# Compilers and Make guide

## TL;DR
* The compiler is the tool that processes your high level code, and converts it into something your computer understands.
* The output of the compiler is *specific* to your computer configuration. 
* Make uses the `Makefile` config to compile code.

## Compilation process

## Computer arch

## Cross compilation

## Using make 
***
Sources on where to learn more:
* [The GNU Make Book](https://learning.oreilly.com/library/view/-/9781457189883/). By John Graham-Cumming.
* [Bare Metal C](https://learning.oreilly.com/library/view/bare-metal-c/9781098130268/). By Steve Oualline.
* [Embedded Systems Object-Oriented Programming in C and C++](https://learning.oreilly.com/videos/-/9781800563148/). By Bohobiom Incorporated Ltd.
***

## CMake Basic steps:
1. Create a subdirectory with the name you'll identify the program.
2. Create a *CMakeLists.txt* file whithin the subdirectory.
3. On the document, add the following lines:
   1. cmake_minimum_required(VERSION 3.5.1)
   2. project(hello)
   3. add_executable(hello hello.cpp)
   
   4. set(CMAKE_SYSTEM_NAME Linux)
   5. set(CMAKE_SYSTEM_PROCESSOR arm)
   6. SET(CMAKE_CXX_FLAGS "--std=c++11")
   7. set(CMAKE_C_COMPILER /usr/bin/arm-linux-gnueabi-gcc)
   8. set(CMAKE_CXX_COMPILER /usr/bin/arm-linux-gnueabi-g++)
   9.  set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
   10. set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
   11. set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
   12. set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
4. Save 
5. Run CMake:
   1. mkdir build && cd build && cmake ..
6. Build the application:
   1. make

Comments: 
    The suggested way to cross compile code is by using [toolchains](https://cmake.org/cmake/help/v3.6/manual/cmake-toolchains.7.html). These predefine the necesarry rules needed for the platform.
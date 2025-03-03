# TL;DR
* The compiler is the tool that processes your high level code, and converts it into something your can run.
* The output of the compiler is *specific* to your computer configuration. 
* Make uses the `Makefile` config to compile code.
![meme8_No-compilation](https://github.com/user-attachments/assets/387df25e-1260-47b0-bb37-abf806b8daf6)

How compilation works in Linux systems: https://learning.oreilly.com/library/view/how-linux-works/9781098128913/c16.xhtml#h1-500402c16-0002

***

## Compilation process
1. Preprocessor
> * Substitudes Macros
> * Checks for syntax errors
1. Compiler 
High level code -> assembly
1. Assembler
Assembler -> executables as .o (Object) files
1. Linker
Joins .o files -> binary

https://youtu.be/2YfM-HxQd_8?si=ryGwmjAWzMQH8CRr

***
### Linker 

![ExksMzwWYAUvDyl](https://github.com/user-attachments/assets/6a7657ad-9be0-4e93-807d-6c3b3a24ff10)

#### Whats linking?
The collecting and combining various pieces of code and data into a single file that can be loaded (copied) into memory and executed.
[Carnegie Mellon](http://csapp.cs.cmu.edu/2e/ch7-preview.pdf)

> The linker’s job is to take all the object files that make up a program and put them together. The linker must know exactly what the memory layout of your device is so it can fit the program into memory. It’s also responsible for connecting external symbols in one file with their actual definitions in another. This process is called linking symbols.


#### How does this relates to libraries?

> A library is a collection of object (.o) files in an archive format. 

So basically the linker indicates how the assembly files should be combined to create the final executable.

The linker uses the LinkerScript.ld, where it is specified the system memory. 
This script contains where the Flash and RAM start, and how long are they.

* The map file tells you where the functions in your code are stored in memory
* The firmware file `startup_stm32fxx.s` (an assembly language file) contains the code that defines the ISR and specifications for other memory segments.

| Section name | What is it for |
| ------------ | -------------- |
| text.<name> | Read-only data and code|
| rodata | Read-only data |
| data | Initialized data |
| bss | Data initialized to zero |
| COMMON | Uninitialized data | 
| .isr_vector | Interrupt and reset handlers that must go in a specific place |

***
## Computer arch

Refers to how your computer components share and process data.

![3-s2 0-B9780124158221000027-f02-01-9780124158221](https://github.com/user-attachments/assets/9ab66de6-5097-4bc2-ad05-6631f4b757d0)


### Instruction set

| **CISC** | **RISC** | **RISC V** |
| -------- | -------- | ---------- |
| *Complete Instruction Set Computer* | *Reduced Instruction Set Computer* | *Open Source* |
| Complete set of instructions, can take more than 1 cycle | Single instruction per cycle | *Open Source* |
| Optimization is based on hardware | Optimization is software based | *Open Source* |
| Utilizes micro-transactions | Compiler manages the operations | *Open Source* |
| Variable instruction encoding | Fixed encoding | *Open Source* |
| Easily manages complex addresses | Needs help when a complex address is asserted | *Open Source* |
| High throughput | Pipelines instructions | *Open Source* |
| AMD and Intel? | ARM owned | *Open Source* |


### Bus of data
#### Von Neumann

Used on microprocessors. What your probably using 😀 .

The CPU is made out of ALU, Registes, Control Unit and a memory unit.
The CPU communicates with all the components through a single bus, which can cause bandwidth limitations.

#### Hardvard

Used on `microcontrolles/mcus`. Like an Arduino.

Has different busses for reading data memory and program memory. Effectively reducing the CPU terminals to access info. 

### Word size

![Difference-Between-8-bit-16-bit-and-32-bit-Microcontrollers](https://github.com/user-attachments/assets/0732126b-2ae8-41c1-8e07-36f5ac6e0788)

Refers to the number of bits your CPU can process at a time. This directly affects the size of your variables, and how many CPU cycles takes to process them. 

Until the recent introduction of ARM CPUs, most computers just had x86 (compatible with x64 and x32 applications). 
On the other hand, embedded applications have always varied on this characteristic. There exist 8, 16, 32 and 64 bit processors, mainly because of cost and size restrains. However, the trend seems to support the Arm's 32 and 64 bit for the long run.

## Cross compilation

![EEgot3pXsAAQyro](https://github.com/user-attachments/assets/e37aef51-4cd0-44fe-b0e3-faf8bdc09365)

Cross-compilation: The process of compiling for a different platform that the one that is being built in.
   1. Build system: Where code is (usually written) and built. 
   2. Host system: Where code is executed.


***
Remember, we learn to understand the memes

![dshevrhz58w41](https://github.com/user-attachments/assets/86c4d51f-98b7-4b8e-bb20-5890a49ef629)
![EiKXnHSWsAIBlGJ](https://github.com/user-attachments/assets/96325c2f-787e-4f8a-8805-78b5819703c4)

***
# Using make 
## Running for compile

By default, make will build whats specified at first, this is the defacto target.

    make

If you wish to compile any other target, then do:

    make targetName

The syntax is like:

```
targetName: dependency1
    compiler -flags [args...]
```

*Note:* Targets may also be defined as dependencies, thus calling a compilation chain

**FYI:** Make can also execute bash commands, so that's why you'll sometimes see commands being used in the `Makefile`. 

In fact the syntax, for declaring, using, and even storing [variables](https://www.gnu.org/savannah-checkouts/gnu/make/manual/make.html#Reading) is the same!

![2fanb9](https://github.com/user-attachments/assets/b1215c5f-8395-4ab6-8c93-b37f2b1ab4d1)

***
# Sources on where to learn more:
* [The GNU Make Book](https://learning.oreilly.com/library/view/-/9781457189883/). By John Graham-Cumming.
* [Bare Metal C](https://learning.oreilly.com/library/view/bare-metal-c/9781098130268/). By Steve Oualline.
* [Embedded Systems Object-Oriented Programming in C and C++](https://learning.oreilly.com/videos/-/9781800563148/). By Bohobiom Incorporated Ltd.
* [STM32 makefile examples](https://stm32-base.org/cheatsheets/makefile-options)
* [Example from workshop](https://github.com/ethanhuanginst/STM32CubeIDE-Workshop-2019/blob/master/hands-on/02_stm32_hp141_lcd/Makefile)
***

# CMake Basic steps:
1. Create a sub directory with the name you'll identify the program.
2. Create a *CMakeLists.txt* file whiting the sub directory.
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
    The suggested way to cross compile code is by using [toolchains](https://cmake.org/cmake/help/v3.6/manual/cmake-toolchains.7.html). These pre-define the necessary rules needed for the platform.


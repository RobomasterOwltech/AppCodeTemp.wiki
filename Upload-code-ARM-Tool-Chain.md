# Universal Requirements:

* [ARM gcc tool chain](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm). This includes a compiler, debugger and libraries to develop to an ARM platform. 
* Make. Tool to ease compiling process. 
* Free tools to burn (upload) the code onto the board:
    * STLINK: https://github.com/stlink-org/stlink
    * Install on Windows: https://github.com/stlink-org/stlink/blob/develop/doc/compiling.md#Windows
    * OpenOCD (For debugging): http://openocd.org/getting-openocd/ 

# Steps:
1. Compile the project
> cd AppCodeTemp

> make all
2. Investigate where the Flash starts for your board
> It usually is 0x08000000
3. Upload your binary
> st-flash write yourfile.bin 0x08000000  


* You can virtualize systems on the host Platform, a known tool to do so is [Qemu](https://www.qemu.org/).
  * *file.dtb* is a "devicetree file. It's readen by the Linux Kernel and contains information about a system's hardware. 
* Files withhout extentions are binaries. (In Unix systems). 




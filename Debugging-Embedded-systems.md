# Note
The contents of this page were mostly taken from the chapter [Debugging Tools for Real-Time Systems](https://learning.oreilly.com/library/view/hands-on-rtos-with/9781838826734/699daa80-06ae-4acc-8b93-a81af2eb774b.xhtml)

## File types
| File extension | Meaning | What is it for |
|----------------|---------|----------------|
| .bin | Binary file. | Executable machine code. (For the correct processor arch) |
| .hex | Hex file | Contains both absolute memory addresses and their contents |
| .elf | Executable and Linkable Format | Contains both the executable code as well as a header that is used to cross-reference each memory segment to a source file. This means a single ELF file contains enough information to program the target MCU and also cross-reference all of the source code used to create the binary memory segments. |

If you want to debug code, you **NEED** _.elf_ files

# Segger VS ST-Link 

One of the fun facts about STM-32 boards, is that they are comprised of two elements, the board, whith all your peripherals and MCU, and a ST-Link, that you normally use to program the board, tho, they are completely independent system, if you break your board in two, you might as well use the ST-Link somewhere else.

<img width="361" alt="image" src="https://github.com/user-attachments/assets/ee77e068-af11-42d0-9aca-787a8079423d">

## Few key points

* J-Link is like Segger's ST-Link

## ST-Link

## Segger
[Buy the Segger EDU](https://www.adafruit.com/product/3571)

[Convert the on-board ST-Link to Segger probe.](https://www.segger.com/products/debug-probes/j-link/models/other-j-links/st-link-on-board/#getting-started-with-st-link-on-board)

### How to generate an .svd file 
https://arm-software.github.io/CMSIS_5/SVD/html/svd_SVDConv_pg.html

Probable link to stm32 f3 https://github.com/STMicroelectronics/STM32CubeF3/tree/master/Drivers/CMSIS/docs/SVD/html

# TODO:
* Check how to use _configASSERT_
* Check how to use _assert_param_

# Check the whole book: 

[Hands-On RTOS with Microcontrollers](https://learning.oreilly.com/library/view/hands-on-rtos-with/9781838826734/)
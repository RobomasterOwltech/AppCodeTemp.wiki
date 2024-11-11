# Note
The contents of this page were mostly taken from the chapter [Debugging Tools for Real-Time Systems](https://learning.oreilly.com/library/view/hands-on-rtos-with/9781838826734/699daa80-06ae-4acc-8b93-a81af2eb774b.xhtml)

## File types
| File extension | Meaning | What is it for |
|----------------|---------|----------------|
| .bin | Binary file. | Executable machine code. (For the correct processor arch) |
| .hex | Hex file | Contains both absolute memory addresses and their contents |
| .elf | Executable and Linkable Format | Contains both the executable code as well as a header that is used to cross-reference each memory segment to a source file. This means a single ELF file contains enough information to program the target MCU and also cross-reference all of the source code used to create the binary memory segments. |

If you want to debug code, you **NEED** _.elf_ files



# Check the whole book: 
[Hands-On RTOS with Microcontrollers](https://learning.oreilly.com/library/view/hands-on-rtos-with/9781838826734/)
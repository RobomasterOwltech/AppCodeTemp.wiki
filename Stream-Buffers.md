# Firstly, what is an interrupt

Checkout [Computerphile video](https://www.youtube.com/watch?v=54BrU82ANww) as an intro.
## Key-points
* Interruptions are raised from hardware. So sometimes you'll see them listed as a peripheral 
* Stop main code execution 
* Are kinda like functions, but don't have arguments, nor return value 
* Lower values mean highest priority (0 is the MOST important)
* The interrupt values for some peripherals are usually predefined by the manufacturer. Check the interrupt table, and the vector table. 

## Table of concepts
| Acrronym | Meaning | What it does |
| -------- | ------- | ------------ |
| NVIC     | Nested Vector Interrupt Controller | The special hardware that manages interrupts. Decides what the processor should do when triggered.  | 
| ISR      | Interrupt Service Routine | The function called when the intrrupt triggers |
| IRQ      |  |  |
| Handler  |  |  |
| - | Vector table | List that defines pointers to every possible ISR. These are specified in the .s file in your project. | 


# What are they 
Are bridnges to pass trams of data from an iterruption to a task 
[FreeRTOS Steam Buffers](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/04-Stream-and-message-buffers/02-Stream-buffer-example)

Check the Drivers and ISR file in the [Hands on RTOS with microcontrollers](https://learning.oreilly.com/library/view/hands-on-rtos-with/9781838826734/)


## Samples 
[UART DMA ](https://github.com/PacktPublishing/Hands-On-RTOS-with-Microcontrollers/blob/master/Chapter_10/Src/mainUartDMAStreamBuffer.c)
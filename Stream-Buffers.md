# Firstly, what is an interrupt

Checkout [Computerphile video](https://www.youtube.com/watch?v=54BrU82ANww) as an intro.
## Key-points
* Interruptions are raised from hardware. So sometimes you'll see them listed as a peripheral 
* Stop main code execution 

## Table of concepts
| Acrronym | Meaning | 
| -------- | ------- |
| ISR      |  |
| IRQ      |  |
| Handler  |  |

# What are they 
Are bridnges to pass trams of data from an iterruption to a task 
[FreeRTOS Steam Buffers](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/04-Stream-and-message-buffers/02-Stream-buffer-example)

Check the Drivers and ISR file in the [Hands on RTOS with microcontrollers](https://learning.oreilly.com/library/view/hands-on-rtos-with/9781838826734/)


## Samples 
[UART DMA ](https://github.com/PacktPublishing/Hands-On-RTOS-with-Microcontrollers/blob/master/Chapter_10/Src/mainUartDMAStreamBuffer.c)
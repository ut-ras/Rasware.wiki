# What is a TM4C?

The TM4C is a development board made by TI for embedded systems development on the ARM Cortex M4 platform. In other words, they took a ARM Cortex M4, and slapped it onto a PCB.

The ARM Cortex M4 is a single-core processor that runs at up to 80MHz, with 32kb of RAM and 256kb of ROM:

| Device | Clock speed | RAM | ROM / Storage |
| --- | --- | --- | --- |
| Arduino | 16 MHz | 2KB | 32KB |
| TM4C | 80 MHz | 32KB | 256KB |
| Iphone | 1000 MHz | 8000KB | 32000000KB |
| Laptop | 3500 MHz | 8000KB | 512000000KB |

The processor has a single core, which means that it executes one thing at a time. If multiple things need to run at once, they need to [take turns](tutorial-interrupts).

## Computer Basics
The ARM Cortex M4 uses a [Harvard Architecture](https://en.wikipedia.org/wiki/Harvard_architecture).

In order to run a program, instructions are first loaded from a separate read-only instruction memory (ROM). Those instructions then can store data into a separate data memory (RAM).
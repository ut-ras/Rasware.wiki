# Memory

Computer memory is organized as a continuous block of addresses index by an integer. These integers are typically 32-bit (for 32-bit systems such as ARM Cortex M4 and x86) or 64-bit (for 64 bit systems such as x86-64).

| Description | Address Range |
| --- | --- |
| Flash ROM | 0x0000.0000 - 0x0003FFFF |
| (empty) | 0x0004.0000 - 0x1FFF.FFFF |
| RAM | 0x2000.0000 - 0x2000.7FFF |
| (empty) | 0x2000.8000 - 0x3FFF.FFFF |
| I/O Ports | 0x4000.0000 - 0x400F.FFFF |
| (empty) | 0x4010.0000 - 0xDFFF.FFFF |
| Internal I/O | 0xE000.0000 - 0xE004.1FFF |


```

## Pointers

## The Stack

## The Heap
Plot twist: there's no heap. By default (and by what RASWare uses), the TM4C has no heap memory allocated.

Put your mallocs and callocs away.
There will be no memory leaks today,
because there's no heap memory at all.
Hooray?
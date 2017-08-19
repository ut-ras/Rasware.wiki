[Go to the source code for common.h](https://github.com/ut-ras/Rasware2013/tree/master/RASLib/inc/common.h)

### _Includes_

 * `#include <StellarisWare/inc/hw_types.h>`
 * `#include "uart.h"`

### _Functions_

 * [`Dummy`](#dummy)
 * [`InitializeMCU`](#initializemcu)
 * [`OnHardFault`](#onhardfault)

### _Function Documention_

***

### `Dummy`

Function which does nothing

`void Dummy(void);`

***

### `InitializeMCU`

Sets up the LM4F to use RASLib

`void InitializeMCU(void);`

***

### `OnHardFault`

Set up a function to be called on hard-fault.

`void OnHardFault(tCallback cb, void *data);`

***


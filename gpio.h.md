[Go to the source code for gpio.h](https://github.com/ut-ras/Rasware2013/blob/doxygen-documentation/RASLib/inc/gpio.h)

### Includes

 * `#include "common.h"`

### Functions

 * `void InitializeGPIO(void);`
 * `tBoolean GetPin(tPin pin);`
 * `void SetPin(tPin pin, tBoolean val);`
 * `void SetPinZ(tPin pin);`
 * `void PullUpPin(tPin pin);`
 * `void PullDownPin(tPin pin);`
 * `void CallOnPin(tCallback callback, void *data, tPin pin);`

### Function Documention

***

`void InitializeGPIO(void);`

Initializes GPIO

***

`tBoolean GetPin(tPin pin);`

Gets pin value as a boolean

**Parameters:**
 * `pin` The pin being checked

**Returns:**
 * The boolean value of given pin

***

`void SetPin(tPin pin, tBoolean val);`

Sets pin value as a boolean

**Parameters:**
 * `pin` The pin being set
 * `val` The boolean value the pin is being set to

***

`void SetPinZ(tPin pin);`

Sets a pin into high impedance mode

**Parameters:**
 * `pin` The pin being set to high impedance mode

***

`void PullUpPin(tPin pin);`

Adds a weak pull up resistor to the pin

**Parameters:**
 * `pin` The pin getting a weak pull up resistor 

***

`void PullDownPin(tPin pin);`

Adds a weak pull down resistor to the pin

**Parameters:**
 * `pin` The pin getting a weak pull down resistor

***

`void CallOnPin(tCallback callback, void *data, tPin pin);`

Registers a callback to be called when the pin's value changes, the state of the

**Parameters:**
 * `callback` Pointer to a function that will be called whenever the pin changes
 * `data` Pointer that will be sent as an argument to the callback everytime it
 * `pin` Pin being listened to

***
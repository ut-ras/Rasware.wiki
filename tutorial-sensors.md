# Seeing with your Robot
_How can objects be real if your sensors aren't real?_

This tutorial covers the sensors given to you:
* **IR line sensor**
* **IR distance sensor**

We will also discuss additional sensors you could use:
* _decide whether to do this_

***
### IR Line Sensor
This sensor needs the following header file to access the relevant functions.
```c
#include "RASLib/inc/common.h"
#include "RASLib/inc/linesensor.h"
```

After you include this header in file, create a new c function called _initGPIOLineSensor_. Declare a new tLineSensor and a tBoolean for initialization outside of it, and initialize the tLineSensor inside of it.

```c
static tLineSensor *lSensor;
static tBoolean initialized = false;
void initGPIOLineSensor(void){
    if(initialized){
        return;
    }
    initialized = true;

    //initialize your line sensor - you can use these 8 I/O pins or select your own
    lSensor = InitializeGPIOLineSensor(
        PIN_B5,
        PIN_D0, 
        PIN_D1, 
        PIN_D2, 
        PIN_D3, 
        PIN_E0, 
        PIN_C6, 
        PIN_C7);
}
```
You can find a full list of pins to use at [the GPIO pins page](https://github.com/ut-ras/Rasware/wiki/GPIO-pins)

Now you can create a 
```c
```
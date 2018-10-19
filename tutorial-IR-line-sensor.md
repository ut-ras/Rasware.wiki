# Seeing with your robot
_How can objects be real if your sensors aren't real?_

This tutorial is one of two that covers the following sensors:
* **IR line sensor**
* **[IR distance sensor](https://github.com/ut-ras/Rasware/wiki/tutorial-IR-distance-sensor/)**

***
### IR Line Sensor
This sensor needs the following header files to access the relevant functions.
```c
#include "RASLib/inc/common.h"
#include "RASLib/inc/linesensor.h"
```

After you include this header in file, let's create two functions, _initGPIOLineSensor_ and _gpioLineSensorDemo_. We can use the initializer and your own method to grab the line sensor data for your final robot.

For _initGPIOLineSensor_, declare a new tLineSensor and a tBoolean for initialization outside of it, and initialize the tLineSensor inside of it.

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
You can find a full list of pins to use at [the GPIO pins page](https://github.com/ut-ras/Rasware/wiki/GPIO-pins).

_gpioLineSensorDemo_ should loop until a key is pressed, and on every loop it reads from the
line sensor and output it on the console.
```c
void gpioLineSensorDemo(void){
    Printf("Press any key to quit\n");

    //loop until key is pressed
    while(!KeyWasPressed()){
```
To read from the line sensor, this demo uses [LineSensorReadArray();](https://github.com/ut-ras/Rasware/wiki/linesensor.h#linesensorreadarray). This function requires two parameters: a pointer to the initialized tLineSensor and reference to an array to fill with float data.

This translates to:
```c
        float line[8];
        //LineSensorReadArray fills an array with float values from the sensor.
        //since it passes by reference, the array doesn't need to be explicitly returned.
        if(!LineSensorReadArray(lSensor, line)){
            Printf("Line Sensor Error.\n");
            exit(-1);
        }
```       
For simple error handling, we can use the return of the LineSensorReadArray(), which is a tBool, to check if data was returned properly.

We then want to print out the data onto the console, which is now stored in our `line` variable.
Let's format it like this:
> **Line Sensor: [0.0, 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0]**

So to do this, we want to print out the values of the array in order, so let's use a for loop.

```c
        Printf("Line Sensor: [");
        for(int i = 0; i < 8; i++){
            Printf("%.2f", line[i]);
            if(i < 7)   //format the comma+space unless it's the last entry
                Printf(", ");
        }
        Printf("]");
    }
    Printf("\r");  //'\r' is the carriage return. It clears the line just printed. It can be replaced with \n if you want to keep all the iterations of data.
```

Now you should be able to call both these methods in your main and run it on your robot!
Here's the full code for the IR Line Sensor:

```c
#include "RASLib/inc/common.h"
#include "RASLib/inc/linesensor.h"

static tLineSensor *lSensor;
static tBoolean initialized = false;

void initGPIOLineSensor(void){
    if(initialized){
        return;
    }
    initialized = true;

    //initialize your line sensor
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

void gpioLineSensorDemo(void){
    Printf("Press any key to quit\n");

    //loop until key is pressed
    while(!KeyWasPressed()){
        float line[8];
        //LineSensorReadArray fills an array with float values from the sensor.
        if(!LineSensorReadArray(lSensor, line)){
            Printf("Line Sensor Error.\n");
            exit(-1);
        }
        Printf("Line Sensor: [");
        for(int i = 0; i < 8; i++){
            Printf("%.2f", line[i]);
            if(i < 7)   //format the comma+space unless it's the last entry
                Printf(", ");
        }
        Printf("]");
    }
    Printf("\r");
```
For further reading, visit the [linesensor.h wiki page](https://github.com/ut-ras/Rasware/wiki/linesensor.h), which includes more advanced methods (and documentation) to take data, such as using I2C protocols, bitpacking, and reading every n seconds/microseconds.


***

#### This page references the following pages:
1. [linesensor.h wiki page](https://github.com/ut-ras/Rasware/wiki/linesensor.h#linesensorreadarray)
2. [GPIO pins reference wiki page](https://github.com/ut-ras/Rasware/wiki/GPIO-pins)
3. [GPIO Line Sensor Demo from RASDemo](https://github.com/ut-ras/Rasware/blob/master/RASDemo/GPIOLineSensorDemo.c)
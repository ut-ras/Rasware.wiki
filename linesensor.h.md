[Go to the source code for linesensor.h](https://github.com/ut-ras/Rasware2013/tree/master/RASLib/inc/linesensor.h)

### _Includes_

 * `#include "time.h"`
 * `#include "i2c.h"`

### _Functions_

 * [`InitializeLineSensor`](https://github.com/ut-ras/Rasware2013/wiki/linesensor.h#tlinesensor-initializelinesensorti2c-i2c-unsigned-int-address)
 * [`LineSensorRead`](https://github.com/ut-ras/Rasware2013/wiki/linesensor.h#unsigned-char-linesensorreadtlinesensor-ls-float-threshold)
 * [`LineSensorReadArray`](https://github.com/ut-ras/Rasware2013/wiki/linesensor.h#tboolean-linesensorreadarraytlinesensor-ls-float-array)
 * [`LineSensorBackgroundRead`](https://github.com/ut-ras/Rasware2013/wiki/linesensor.h#void-linesensorbackgroundreadtlinesensor-ls-tcallback-callback-void-data)
 * [`LineSensorReadContinuouslyUS`](https://github.com/ut-ras/Rasware2013/wiki/linesensor.h#void-linesensorreadcontinuouslyustlinesensor-ls-ttime-us)
 * [`LineSensorReadContinuously`](https://github.com/ut-ras/Rasware2013/wiki/linesensor.h#void-linesensorreadcontinuouslytlinesensor-ls-float-s)

### _Function Documention_

***

###`tLineSensor *InitializeLineSensor(tI2C *i2c, unsigned int address);`

Initializes a line sensor with an address on an i2c bus

**Parameters:**
 * `i2c` Pointer to an initialized tI2C, returned by InitializeI2C
 * `address` 2-bit value determined by the solder jumpers on the board

**Returns:**
 * Pointer to an initialized tLineSensor, can be used by the LineSensorRead functions

***

###`unsigned char LineSensorRead(tLineSensor *ls, float threshold);`

Returns the line sensor value measured as a bit-packed byte

**Parameters:**
 * `ls` Pointer to an initialized tLineSensor, returned by InitializeLineSensor
 * `threshold` If the value read from a single IR on the linesensor is above this threshold, it is converted to 1 and then packed into the byte

**Returns:**
 * Value measured from the line sensors as a bit-packed byte, where each bit of the byte corresponds to the value of a single IR senor on the line sensor array

**Notes:**
 * if the line sensor is not continously reading, then the function will busy wait for the results
 * if there is an error in the I2C module, the returned value will be all ones

***

###`tBoolean LineSensorReadArray(tLineSensor *ls, float *array);`

Puts the values read from the line sensor into an array of 8 floats

**Parameters:**
 * `ls` Pointer to an initialized tLineSensor, returned by InitializeLineSensor
 * `array` Array of 8 percentages, each corresponding to an IR sensor in the line sensor array

**Returns:**
 * true if successful, otherwise it returns false and fills the array with infinities

**Notes:**
 * if the line sensor is not continously reading, then the function will busy wait for the results

***

###`void LineSensorBackgroundRead(tLineSensor *ls, tCallback callback, void *data);`

Sets up a line sensor to be run in the background

**Parameters:**
 * `snr` Pointer to an initialized tLineSensor, returned by InitializeLineSensor
 * `callback` Function called the next time the line sensor read completes, in which a call to LineSensorRead will return with the newly obtained value immediately
 * `data` Argument sent to the provided callback function whenever it is called

***

###`void LineSensorReadContinuouslyUS(tLineSensor *ls, tTime us);`

Sets up an line sensor to be read indefinitly

**Parameters:**
 * `snr` Pointer to an initialized tLineSensor, returned by InitializeLineSensor
 * `us` Time between calls to read the line sensor in microseconds

**Notes:**
 * Any following calls to LineSensorRead will return the most recent value
 * If the passed time between calls is less than the time it takes for the line sensor read to complete, the line sensor will fire as fast as possible without overlap

***

###`void LineSensorReadContinuously(tLineSensor *ls, float s);`

Sets up an line sensor to be read indefinitly

**Parameters:**
 * `snr` Pointer to an initialized tLineSensor, returned by InitializeLineSensor
 * `s` Time between calls to read the line sensor in seconds

**Notes:**
 * Any following calls to LineSensorRead will return the most recent value
 * If the passed time between calls is less than the time it takes for the line sensor read to complete, the line sensor will fire as fast as possible without overlap

***

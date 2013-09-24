[Go to the source code for adc.h](https://github.com/ut-ras/Rasware2013/tree/master/RASLib/inc/adc.h)

### _Includes_

 * `#include "gpio.h"`
 * `#include "time.h"`

### _Functions_

 * [`tADC *InitializeADC(tPin pin);`](https://github.com/ut-ras/Rasware2013/wiki/adc.h#tadc-initializeadctpin-pin)
 * [`float ADCRead(tADC *adc);`](https://github.com/ut-ras/Rasware2013/wiki/adc.h#float-adcreadtadc-adc)
 * [`void ADCBackgroundRead(tADC *adc, tCallback callback, void *data);`](https://github.com/ut-ras/Rasware2013/wiki/adc.h#void-adcbackgroundreadtadc-adc-tcallback-callback-void-data)
 * [`void ADCReadContinuouslyUS(tADC *adc, tTime us);`](https://github.com/ut-ras/Rasware2013/wiki/adc.h#void-adcreadcontinuouslyustadc-adc-ttime-us)
 * [`void ADCReadContinuously(tADC *adc, float s);`](https://github.com/ut-ras/Rasware2013/wiki/adc.h#void-adcreadcontinuouslytadc-adc-float-s)

### _Function Documention_

***

###`tADC *InitializeADC(tPin pin);`

Initializes an ADC on a pin

**Parameters:**
 * `pin` Pin plugged into a servo

**Returns:**
 * Pointer to an initialized tADC, can be used by the ADCRead functions

**Notes:**
 * if ADC is not supported in hardware on the given pin, then a null pointer is returned

***

###`float ADCRead(tADC *adc);`

Returns value on a pin used with the tADC provided

**Parameters:**
 * `adc` Pointer to an initialized tADC, returned by InitializeADC

**Returns:**
 * Value measured as a percentage

**Notes:**
 * if the ADC is not continously reading, then the function will busy wait for the results

***

###`void ADCBackgroundRead(tADC *adc, tCallback callback, void *data);`

Sets up an ADC to be run in the background

**Parameters:**
 * `adc` Pointer to an initialized tADC, returned by InitializeADC
 * `callback` Function called the next time the ADC updates, in which a call to ADCRead will return with the newly obtained value immediately
 * `data` Argument sent to the provided callback function whenever it is called

***

###`void ADCReadContinuouslyUS(tADC *adc, tTime us);`

Sets up an ADC to read indefinitly

**Parameters:**
 * `adc` Pointer to an initialized tADC, returned by InitializeADC
 * `us` Time between calls to read the ADC specified in micro seconds

**Notes:**
 * Any following calls to ADCRead will return the most recent value
 * If the passed time between calls is less than the time it takes for the ADC to complete, the ADC will read as fast as possible without overlap

***

###`void ADCReadContinuously(tADC *adc, float s);`

Sets up an ADC to read indefinitly

**Parameters:**
 * `adc` Pointer to an initialized tADC, returned by InitializeADC
 * `s` Time between calls to read the ADC specified in seconds

**Notes:**
 * Any following calls to ADCRead will return the most recent value
 * If the passed time between calls is less than the time it takes for the ADC to complete, the ADC will read as fast as possible without overlap

***

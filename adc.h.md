[Go to the source code for adc.h](https://github.com/ut-ras/Rasware2013/tree/master/RASLib/inc/adc.h)

### _Includes_

 * `#include "gpio.h"`
 * `#include "time.h"`

### _Functions_

 * [`InitializeADC`](https://github.com/ut-ras/Rasware2013/wiki/adc.h#initializeadc)
 * [`ADCRead`](https://github.com/ut-ras/Rasware2013/wiki/adc.h#adcread)
 * [`ADCBackgroundRead`](https://github.com/ut-ras/Rasware2013/wiki/adc.h#adcbackgroundread)
 * [`ADCReadContinuouslyUS`](https://github.com/ut-ras/Rasware2013/wiki/adc.h#adcreadcontinuouslyus)
 * [`ADCReadContinuously`](https://github.com/ut-ras/Rasware2013/wiki/adc.h#adcreadcontinuously)

### _Function Documention_

***

### [`InitializeADC`](#initializeadc)

Initializes an ADC on a pin

`tADC *InitializeADC(tPin pin);`

**Parameters:**
 * `pin` Pin plugged into a servo

**Returns:**
 * Pointer to an initialized tADC, can be used by the ADCRead functions

**Notes:**
 * if ADC is not supported in hardware on the given pin, then a null pointer is returned

***

### [`ADCRead`](#adcread)

Returns value on a pin used with the tADC provided

`float ADCRead(tADC *adc);`

**Parameters:**
 * `adc` Pointer to an initialized tADC, returned by InitializeADC

**Returns:**
 * Value measured as a percentage

**Notes:**
 * if the ADC is not continously reading, then the function will busy wait for the results

***

### [`ADCBackgroundRead`](#adcbackgroundread)

Sets up an ADC to be run in the background

`void ADCBackgroundRead(tADC *adc, tCallback callback, void *data);`

**Parameters:**
 * `adc` Pointer to an initialized tADC, returned by InitializeADC
 * `callback` Function called the next time the ADC updates, in which a call to ADCRead will return with the newly obtained value immediately
 * `data` Argument sent to the provided callback function whenever it is called

***

### [`ADCReadContinuouslyUS`](#adcreadcontinuouslyus)

Sets up an ADC to read indefinitly

`void ADCReadContinuouslyUS(tADC *adc, tTime us);`

**Parameters:**
 * `adc` Pointer to an initialized tADC, returned by InitializeADC
 * `us` Time between calls to read the ADC specified in micro seconds

**Notes:**
 * Any following calls to ADCRead will return the most recent value
 * If the passed time between calls is less than the time it takes for the ADC to complete, the ADC will read as fast as possible without overlap

***

### [`ADCReadContinuously`](#adcreadcontinuously)

Sets up an ADC to read indefinitly

`void ADCReadContinuously(tADC *adc, float s);`

**Parameters:**
 * `adc` Pointer to an initialized tADC, returned by InitializeADC
 * `s` Time between calls to read the ADC specified in seconds

**Notes:**
 * Any following calls to ADCRead will return the most recent value
 * If the passed time between calls is less than the time it takes for the ADC to complete, the ADC will read as fast as possible without overlap

***
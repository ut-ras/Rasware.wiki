[Go to the source code for pwm.h](https://github.com/ut-ras/Rasware2013/tree/master/RASLib/inc/pwm.h)

### _Includes_

 * `#include "gpio.h"`

### _Functions_

 * [`InitializePWM`](https://github.com/ut-ras/Rasware2013/wiki/pwm.h#tpwm-initializepwmtpin-pin-float-freq)
 * [`SetPWM`](https://github.com/ut-ras/Rasware2013/wiki/pwm.h#void-setpwmtpwm-pwm-float-duty-float-phase)

### _Function Documention_

***

###`tPWM *InitializePWM(tPin pin, float freq);`

Initializes a PWM signal for a pin

**Parameters:**
 * `pin` Pin that will output a PWM signal
 * `freq` Frequency of the signal, must be specified in hertz

**Returns:**
 * Pointer to an initialized tPWM, can be used by the SetPWM function

**Notes:**
 * If the number of frequencies passes the number of available modules, which is currently 12, then a null pointer is returned

***

###`void SetPWM(tPWM *pwm, float duty, float phase);`

Sets a PWM duty cycle and phase

**Parameters:**
 * `pwm` Initialized tPWM, returned by InitializePWM
 * `duty` Duty cycle of signal, specified as a percentage
 * `phase` Phase of signal, specified as a percentage

***

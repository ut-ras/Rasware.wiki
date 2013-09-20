[Go to the source code for motor.h](https://github.com/ut-ras/Rasware2013/blob/doxygen-documentation/RASLib/inc/motor.h)

### Includes

 * `#include "gpio.h"`

### Functions

 * `tMotor *InitializeMotor(tPin a, tPin b, tBoolean brake, tBoolean invert);`
 * ` void SetMotor(tMotor *mtr, float speed);`

### Function Documention

***

`tMotor *InitializeMotor(tPin a, tPin b, tBoolean brake, tBoolean invert);`

Initializes a motor on a pair of pins

**Parameters:**
 * `a` Pin that should plug into the IN1 motor line
 * `b` Pin that should plug into the IN2 motor line
 * `brake` Flag to enable breaking when the motor is set to 0 speed
 * `invert` Flag to switch the direction that the motor will turn

**Returns:**
 * Pointer to an initialized tMotor, can be used by the SetMotor function

***

` void SetMotor(tMotor *mtr, float speed);`

Sets a motor speed

**Parameters:**
 * `mtr` Pointer to an initialized tMotor, returned by InitializeMotor
 * `speed` Float on range [-1, 1] where -1 means maximum backward speed and 1 means maximum forward speed

***


[Go to the source code for pwm.h](https://github.com/ut-ras/Rasware2013/blob/doxygen-documentation/RASLib/inc/pwm.h)

### Includes

 * `#include "gpio.h"`

### Functions

 * `tPWM *InitializePWM(tPin pin, float freq);`
 * `void SetPWM(tPWM *pwm, float duty, float phase);`

### Function Documention

***

`tPWM *InitializePWM(tPin pin, float freq);`

Initializes a PWM signal for a pin

**Parameters:**
 * `pin` Pin that will output a PWM signal
 * `freq` Frequency of the signal, must be specified in hertz

**Returns:**
 * Pointer to an initialized tPWM, can be used by the SetPWM function

**Notes:**
 *  * Note: If the number of frequencies passes the number of available modules, which is currently 12, then a null pointer is returned

***

`void SetPWM(tPWM *pwm, float duty, float phase);`

Sets a PWM duty cycle and phase

**Parameters:**
 * `pwm` Initialized tPWM, returned by InitializePWM
 * `duty` Duty cycle of signal, specified as a percentage
 * `phase` Phase of signal, specified as a percentage

***
[Go to the source code for servo.h](https://github.com/ut-ras/Rasware2013/tree/master/RASLib/inc/servo.h)

### _Includes_

 * `#include "gpio.h"`
 * `#include "pwm.h"`

### _Functions_

 * [`InitializeServo`](https://github.com/ut-ras/Rasware2013/wiki/servo.h#tservo-initializeservotpin-pin)
 * [`SetServo`](https://github.com/ut-ras/Rasware2013/wiki/servo.h#void-setservotservo-servo-float-value)

### _Function Documention_

***

###`tServo *InitializeServo(tPin pin);`

Initializes a servo on a pin

**Parameters:**
 * `pin` Pin plugged into a servo

**Returns:**
 * Pointer to an initialized tServo, can be used by the SetServo function

***

###`void SetServo(tServo *servo, float value);`

Sets a servo to a specified position

**Parameters:**
 * `servo` Pointer to an initialized tServo, returned by InitializeServo
 * `value` Float on range [0,1] representing the desired position of the servo

**Notes:**
 * Servo output is 50hz with 2.5% to 12.5% duty cycle, centered at 7.5%. This function sets a servo value, with 0.0 being 2.5% and 1.0 being 12.5%

***

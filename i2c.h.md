[Go to the source code for i2c.h](https://github.com/ut-ras/Rasware2013/tree/master/RASLib/inc/i2c.h)

[
    void I2CBackgroundRequest(tI2C *i2c, unsigned char addr, 
                              const unsigned char *sendData, unsigned int sendLen,
                              unsigned char *recData, unsigned int recLen,
                              tCallback callback, void *cbdata);
](www.google.com)
### _Includes_

 * `#include "common.h"`
 * `#include "gpio.h"`

### _Functions_

 * [`tI2C *InitializeI2C(tPin sda, tPin scl);`](https://github.com/ut-ras/Rasware2013/wiki/i2c.h#ti2c-initializei2ctpin-sda-tpin-scl)
 * [`tBoolean I2CSuccess(tI2C *i2c);`](https://github.com/ut-ras/Rasware2013/wiki/i2c.h#tboolean-i2csuccessti2c-i2c)
 * [`void I2CBackgroundSend(tI2C *i2c, unsigned char addr, `](https://github.com/ut-ras/Rasware2013/wiki/i2c.h#void-i2cbackgroundsendti2c-i2c-unsigned-char-addr-)
 * [`tBoolean I2CSend(tI2C *i2c, unsigned char addr, `](https://github.com/ut-ras/Rasware2013/wiki/i2c.h#tboolean-i2csendti2c-i2c-unsigned-char-addr-)
 * [`void I2CBackgroundReceive(tI2C *i2c, unsigned char addr, `](https://github.com/ut-ras/Rasware2013/wiki/i2c.h#void-i2cbackgroundreceiveti2c-i2c-unsigned-char-addr-)
 * [`tBoolean I2CReceive(tI2C *i2c, unsigned char addr, `](https://github.com/ut-ras/Rasware2013/wiki/i2c.h#tboolean-i2creceiveti2c-i2c-unsigned-char-addr-)
 * [`tBoolean I2CRequest(tI2C *i2c, unsigned char addr, `](https://github.com/ut-ras/Rasware2013/wiki/i2c.h#tboolean-i2crequestti2c-i2c-unsigned-char-addr-)

### _Function Documention_

***

###`tI2C *InitializeI2C(tPin sda, tPin scl);`

Initializes an I2C module on a pair of pins

**Parameters:**
 * `sda` [TODO: describe sda]
 * `scl` [TODO: describe scl]

**Returns:**
 * Pointer to a I2C module used by other i2c functions

***

###`tBoolean I2CSuccess(tI2C *i2c);`

Checks if the previous i2c transaction was successful

**Parameters:**
 * `i2c` An initialized I2C module, which is returned by InitializeI2C

**Returns:**
 * true if the previous i2c transaction was successful

***

###`void I2CBackgroundSend(tI2C *i2c, unsigned char addr, 
                           const unsigned char *data, unsigned int len,
                           tCallback callback, void *cbdata);`

Sends data to an I2C address

**Parameters:**
 * `i2c` An initialized I2C module, which is returned by InitializeI2C
 * `addr` I2C address where data is being sent
 * `data` Pointer to array of byes being sent
 * `len` Number of bytes in data array
 * `callback` Function that will be called when the data has been sent
 * `cbdata` Argument sent to the callback whenever it is called

***

###`tBoolean I2CSend(tI2C *i2c, unsigned char addr, `

Sends data to an I2C address

**Parameters:**
 * `i2c` An initialized I2C module, which is returned by InitializeI2C
 * `addr` I2C address where data is being sent
 * `data` Pointer to array of byes being sent
 * `len` Number of bytes in data array

**Returns:**
 * true if successful

***

###`void I2CBackgroundReceive(tI2C *i2c, unsigned char addr, `

Receives data from an I2C address

**Parameters:**
 * `i2c` An initialized I2C module, which is returned by InitializeI2C
 * `addr` I2C address where data is being received
 * `data` Pointer to array of byes to store the data received
 * `len` Number of bytes allocated in the data array
 * `callback` Function that will be called when all of the data is received
 * `cbdata` Argument sent to the callback whenever it is called

***

###`tBoolean I2CReceive(tI2C *i2c, unsigned char addr, `

Receives data from an I2C address

**Parameters:**
 * `i2c` An initialized I2C module, which is returned by InitializeI2C
 * `addr` I2C address where data is being received
 * `data` Pointer to array of byes to store the data received
 * `len` Number of bytes allocated in the data array

**Returns:**
 * true if successful

***

###`void I2CBackgroundRequest(tI2C *i2c, unsigned char addr, `

Requests data from an I2C address (nonblocking). This is the same as two sequential send and recieve calls but takes place in the internal state machine.

**Parameters:**
 * `i2c` An initialized I2C module, which is returned by InitializeI2C
 * `addr` I2C address where data is being requested
 * `sendData` Pointer to array of byes being sent
 * `sendLen` Number of bytes allocated in the send data array
 * `recData` Pointer to array of byes to store the data received
 * `recLen` Number of bytes allocated in the receive data array
 * `callback` Function that will be called when all of the data is received
 * `cbdata` Argument sent to the callback whenever it is called

***

###`tBoolean I2CRequest(tI2C *i2c, unsigned char addr, `

Requests data from an I2C address (blocking). This is the same as two sequential send and recieve calls but takes place in the internal state machine.

**Parameters:**
 * `i2c` An initialized I2C module, which is returned by InitializeI2C
 * `addr` I2C address where data is being requested
 * `sendData` Pointer to array of byes being sent
 * `sendLen` Number of bytes allocated in the send data array
 * `recData` Pointer to array of byes to store the data received
 * `recLen` Number of bytes allocated in the receive data array

**Returns:**
 * true if successful

***
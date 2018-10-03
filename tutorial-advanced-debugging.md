# Advanced Debugging Techniques

## Logic Analyzer
You probably can't afford a logic analyzer. But if you can, or someone has lent you theirs, you can set a pin to go high during an operation, pulse or toggle on a certain event, or transmit some other information. Then, if you probe the GPIO output pin, you can get precise, unobtrusive debug information.

For example:
```
// This function does something stupid such as calculating
// 10 digits of pi using Monte Carlo Methods
void expensiveFunction() {
    SetPin(PIN_F1, true);
    doStuff();
    SetPin(PIN_F1, false);
}
```
When probing pin F1, assuming no other functions modify that pin, the length of the positive pulse is then the amount of time taken to run this function.

**NOTE**: This can also be done with an oscilloscope. You can check out Oscilloscope probes at the ECE checkout desk, or use the RAS Oscilloscope.

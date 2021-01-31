This is a simple sketch to demonstrate the basic functions in the library. It requires no external LEDs since it makes use of the builtin LED.

It first performs a typical fade function using set() and a for-next loop with a delay.

Then it does the same thing again, but uses the set(<target>,<speed>) method which lets the library take care of the fading while the program is free to continue normal processing.
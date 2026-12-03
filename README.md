Bare-metal code for the ATmega328P, written directly against the datasheet. Every peripheral folder contains:

Code — register-level driver code, no Arduino library calls
Doc — peripheral explanation, AVR implementation notes, code walkthrough, and a bug log.

All programs were flashed into a ATmega328P sitting on an Arduino UNO. 

The entire code is written in Arduino IDE with bare metal register writes and organizing this code into configurable functions
Currently porting the same structure — register-level drivers, per-peripheral docs, bug logs — to the STM32G474RE.

Some code files do not have documents, mainly in the mini projects folder. 

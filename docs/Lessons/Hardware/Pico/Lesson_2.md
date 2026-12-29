---
tags:
  - pico
  - paulmcwhorter
---

## Understanding & using breadboards
- Simple circuit to blink external LED Pico W has 40 pins 
- With USB at top and looking at top of Pico W. Top left pin is 1, bottom left pin is 20, bottom right pin is 21, top right pin is 40
- So numbered counterclockwise.
- Using Physical pin 20 which is GPIO 15  
- GPIO 15 is connected to long leg LED (red) 
- Short leg of LED TO 220 ohm Resistor 
- other leg of resistor to physical pin 18-GND 
- Insert Pico W into pin one end of breadboard 
- Program:
``` python
from machine import Pin 
from time import sleep 
redLED = Pin (15, Pin.OUT) 
redLED.value(0) #redLED.off() also works 
while True: 
	redLED.value(1) 
	sleep(1) 
	redLED.value(0) 
	sleep(1) 

```
- Homework: Make a program to blink SOS 
#pico
#paulmcwhorter


---
tags:
  - pico
  - paulmcwhorter
---

First Program 
- Hold down back white button on pico w & plug in USB 
- Should show up as USB 2040 device 
- On raspberry pi website find micro python download for Pico W. Drag & drop downloaded file to pico w. It disappears from file manager 
- Use thonny for IDE 
- Make sure in bottom right of thonny its raspberry pi pico selected.
- print ("Hello World") -in thonny console to check.
- Program to turn on built in LED 
``` python
from machine import Pin 
from time import sleep 
MyLED = Pin('LED', Pin.OUT)
myLED.value(1) # myLED.on() also works
myLED.value(0) #myLED.off() also works 
while True: 
	myLED.value(1) 
	sleep(1) 
	myLED.value(0) 
	sleep (.1) 

```
Homework - how fast blink & perceive on/off rather than just blink dim 

#pico


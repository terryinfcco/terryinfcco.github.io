---
tags:
  - pico
  - paulmcwhorter
---

### Analog voltages from Potentiometer 
- potentiometer - 3 legs 
- Look at pot side with 3 grooves 
- left pin is ground & right pin is 3.3 v 
- When turn so arrow at gnd - read 0 arrow at 3.3 v - read 3.3 v 
- read the center leg with a GPIO pin - 0 to 3.3 v 
- Need to use one of ADC (Analog to Digital Converter) pins
- ADC 0, 1, 2: Physical pins 31, 32, 34 
- Using ADC 2, gnd on pin 38, 3.3 v pin 36
- He recommends using 3.30 and gnd rails on outside edges of breadboard
``` python
import machine 
from time import sleep 
potPin = 28 # ADC2 is GPIO 28, physical pin 34 
myPot = machine.ADC(potPin) # potentiometer object 
while True: 
	potVal = myPot.read_u16()
	print(potVal) # Print the value so you know it's working 
	sleep(.5)
``` 
- Reads 65535 at max not 3.3v
- About 400 at low 
- reading bits not volts 
- the u16 on read_u16 says read 16 bits, therefore 65535 at max
- ![[potimage 1.png]]
- As the value on the potentiometer goes from zero to 3.3 v the reading the pico sees goes from 430 to 65535
- So we need slope of the line to know how many volts we're getting at any reading on the GPIO pin
- slope = (y2-y1) / (x2-X1)
- slope = (3.3 - 0) / (65535 - 430)
- slope = 3.3/65105
- then a voltage for a particular raw valve   
- voltage = (3.3/65105) * potVal - ((430 * 3.3) / 65105)
- So in python 
``` python
voltage = (3.3/65105) * potVal - (430*3.3/65105) 
print (voltage) 

```
- Homework - read the same circuit so output values are 0 to 100 
- my lowest is 224, highest 65534 

#pico
#paulmcwhorter


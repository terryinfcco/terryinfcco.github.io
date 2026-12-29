## Understanding RGB LED 
- Red Green Blue LED 
- Need: 3 mf Jumpers - use red, green, blue (no green), using yellow
- RGB LED-4 leds, clear - Ground is longest leg.
- 3-330 Ohm resistors 
- Typically RGB LED Left to Right: Red, gnd, green, blue
- GND to Pin 39 
- Blue to 330 resistor to pin 33 
- Green to 330 resistor to pin 35 
- Red to 330 resistor to Pin 37 
- in Python 3 shell 
```
import RPi.GPIO as GPIO 
GPIO.setmode(GPIO.BOARD) 
rPin = 37 
gPin = 35 
bPin = 33 
GPIO.setup (rPin, GPIO.OUT) 
GPIO.setup (gPin, GPIO.OUT) 
GPIO.setup (bPin, GPIO.OUT) 

GPIO.output(rPin, 1) # then 0
GPIO.output(gPin, 1) # then 0
GPIO.output(bPin, 1) # then 0

```
- Homework Buttons to furn on & off each color 
- I did well on this homework Lesson 12 
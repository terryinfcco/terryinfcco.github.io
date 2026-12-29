
## Lesson 6 GPIO inputs, Pull up and pull down resistor 
- F-f jumper connect pin 1 to pin 40 to connect 3.3v to GPIO on pin 40 
- 3.3V reads as a 1, 0v reads as a 0
```
import RPi.GPIO as GPIO 
from time import sleep
GPIO.setmode(GPIO.BOARD) 
inPin = 40 
GPIO.setup(inPin, GPIO.IN) 
readVal = GPIO.input(inPin) 
print(readVal) # expect to get 1 
GPIO.cleanup 
```
- now Connect 40 to 39 (gnd) - expect Ø 
- To loop and check the pin 
```
try: 
	while True: 
		readVal = 6PIO.input(inPin) 
		print (readVal] 
		sleep(1)
	except Keyboard Interrupt: 
		GPIO.cleanup() 
```

- If wire not connected to either 3.3 or GND the result is 0 or 1 randomly (floating input) 
- If you connect pin 40 to a switch and the other side of the switch to 3.3v,  when switch is closed reads 1, but when switch is open might read either 0 or 1. 
- When switch is open pin 40 sees the 3.3V but when closed the 3.3v flows to gnd, not to pin 40 and Pin 40 sees Øv 
- He made the circuit. Legs that are parallel are not connected, legs across from each other are always connected
- sort of point at each other. Straddle trench in center of bread board parallel pins on either side of trench. This is a pull up resistor 
- When switch open see 0,  closed see 1 
- Homework control LED with button - press to light LED 
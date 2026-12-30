
## GPIO inputs from button Switch 
- Pull up resistor can be done internally on Rapberry Pi 
- Connect switch to pin 40 & ground - no 10K resistor and no wire to 3.3 v 
New code: 
```
from time import sleep 
import RPi.GPIO as GPIO 
delay = .1 
inPin = 40 
outPin = 38 
GPIO.setmode(GPIO.BOARD) 
GPIO.setup(outPin.GPIO.OUT) 
GPIO.setup(inPin, GPIO.IN, Pull_up_down=GPIO.PUD_UP) 
try: 
	while True: 
		readVal = GPIO.input(inPin) 
		if readVal == True: 
			GPIO.Output (outPin, False) 
		if readVal == False: 
			GPIO.Output (outPin, True) 
		sleep (delay)
except KeyboardInterrupt: 
	GPIO.cleanup() 

```
## Homework - 23 lines of code for him. 

- use button as toggle
- start LED off 
- after that use switch as toggle 

## PMW RPi Lesson 8

He did reverse of me - when button from 0 to 1 toggle LED. I toggled when went from 1 to 0 
He then did it on button down 
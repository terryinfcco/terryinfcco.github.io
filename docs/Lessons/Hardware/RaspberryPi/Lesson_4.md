---
tags:
 - paulmcwhorter
 - raspberrypi
 - led
---
# 2. Paul McWhorter Lesson 4 Understanding and Using GPIO pins 

- Pi 3 is 192.168.86.35, hostname: pi400sd 

## GPIO Pins
- PIN 1 is inside pin furthest from USB ports. 
- Pins on breadboard top left = pin 1, top right pin 2 
- bottom left 39, bottom right 40. 
- 2 columns - left / inside pins odd, right outside pins even. 
- Other numbering systems, have to explicitly tell python which system you're using. 
- 2 3.3v fixed output 
- 2 5v fixed output 
- 6 grounds 
- Some Pins GPIO only 11-15, 29-57, 10, 12, 16, 18, 22, 32, 36-40
- Some dual purpose - he doesn't use these for GPIO: I2C, SP1, UART 
## Bread board 
- colums connected but not across center 
- rows not connected 
- When wiring start at plus when hooking up, 
- GPIO --> resistor --> led long leg → led short leg --> ground
- 1st circuit uses pin 9 gnd, pin 11 GPIO (+), 330 ohm resistor 
- Direction of resistor doesn't matter. 
- Confirm circuit works by connecting to pin 1 which is 3.3V 
- He did this using the python shell
 
``` python
import RPi.GPIO as GPIO #import library 
GPIO.setmode(GPIO.BOARD) #Set mode to BOARD (not BCM) 
GPIO.setup(11, GPIO.OUT) #Pin 11 is an output 
GPIO.output(11, True) # Turn on LED. 1 also works
GPIO.output (11, False) # Turn off LED. O also works 
GPIO, cleanup () # reset GPIO pins 
```

- Redid using BCM and pin 17 
- Also talked about import time, time.sleep () 
- Homework - write Program that asks user how times do you want to blink LED, then blink LED and ask again. 

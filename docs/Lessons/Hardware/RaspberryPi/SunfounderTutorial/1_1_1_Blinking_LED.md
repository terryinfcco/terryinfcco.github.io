# 1.1.1 Blinking Led
## Sunfounder Tutorial Raphael Kit

### Hardware
- GPIO17 to LED long leg
- Diagram shows triangle with the flat edge to the left - long leg
- On the right point is a vertical line - short leg
- LED short leg to 220 ohm resistor
- other leg of 220 ohm resistor to GND
- They used hardware pin 9 which is the 5th pin on the left side 
- It's just above GPIO17

### Software

``` python
from gpiozero import LED
from time import sleep

# Initialize the LED on GPIO pin 17
led = LED(17)

try:
    # Start an infinite loop to toggle the LED
    while True:
        # Turn on the led and print to the console
        led.on()
        print("...LED ON")

        # wait half a second while the led is on
        sleep(0.5)

        # Turn off the LED and print to the console
        led.off()
        print("...LED OFF")

        # Wait for half a second while the led is off
        sleep(0.5)

except KeyboardInterrupt:
    # Gracefully handle Ctrl+C
    # GPIOZERO handles cleanup of GPIO automatically on exit.
    pass
```

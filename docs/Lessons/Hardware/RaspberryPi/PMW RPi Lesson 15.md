## Lesson 15 Analog Input ADC0834 
- Raspberry has no analog input, pwm doesn't work for input. Analog to Digital Converter. Look for ADC0834 
- Hook up the T cable to breadboard 
- ALL Dual in line packages have a notch on the top at one end - this is a 14 pin package. 
- With notch at top pins on left are 1-7 starting at top, 8-14 starting at bottom right. So it's numbered counterclockwise. 
- On bread board he has notch to left 
- There is a library to manage this.
- Hooks to 3 GPIO pins - 17, 18, 27 (BCM mode)
- Channel 0 (pin 3 on the ADC0834) is hooked to the center leg of the potentiometer
- Could have up to 4 potentiometers on channels 0-3
- Operates at 5v. He grabs the 5v from the Raspberry Pi and makes a power rail
- Does a lot checking against the schematic because it's a complicated build 
- Schematic on toptechboy.com lesson 15 
- file:///home/terry/Dropbox/obsidian_vault/Raspberry%20Pi/PaulMcWhorter/analog-injpg-1024x391.jpg
![[analog-injpg-1024x391.jpg]]
- also copy ADC0834 library (at end of this note)
- Switching to Thonny for editor - he's using python 3.7.3
- Save library code in Python/ADC0834.py 
- mv ADC0834.py /usr/lib/python3.7 (sudo) 
- new file anin.py 
``` python
import RPi.GPIO as GPIO 
import ADC0834 
from time import sleep
GPIO.setmode(GPIO.BCM) # (the library uses BCM )
ADC0834.setup() # initializes - no parameters because we're doing the standard hookup
try: 
	while True: 
		analogVal = ADC0834.getResult(0) # Here's where we tell the library which channel
		print(analogVal) 
		sleep(.2) 
except KeyboardInterrupt:
	GPIO.cleanup()
	print("Exited cleanly")
```
- Value should go from 0 to 255 on potentiometer 
- Moved wire & changed channel in code to use channels 1, 2, 3 
- Homework - control led and use pwm - led brightness matches potentiometer

``` python
#!/usr/bin/env python3
#-----------------------------------------------------
#
#		This is a program for all ADC chip. It 
#	convert analog singnal to digital signal.
#
#		This program is most analog signal modules' 
#	dependency. Use it like this:
#		`import ADC0834`
#		`sig = ADC0834.getResult(chn)`
#
#	*'chn' should be 0,1,2,3 represent for ch0, ch1, ch2, ch3
#	on ADC0834
#		

import RPi.GPIO as GPIO 
import time

ADC_CS  = 17
ADC_CLK = 18
ADC_DIO = 27

# using default pins for backwards compatibility
def setup(cs=17,clk=18,dio=27):
    global ADC_CS, ADC_CLK, ADC_DIO
    ADC_CS=cs
    ADC_CLK=clk
    ADC_DIO=dio
    GPIO.setwarnings(False)
    GPIO.setmode(GPIO.BCM)			# Number GPIOs by BCM mode
    GPIO.setup(ADC_CS, GPIO.OUT)		# Set pins' mode is output
    GPIO.setup(ADC_CLK, GPIO.OUT)		# Set pins' mode is output

def destroy():
    GPIO.cleanup()

# using channel = 0 as default for backwards compatibility
def getResult(channel=0):	 				# Get ADC result, input channel

    sel = int(channel > 1 & 1)
    odd = channel & 1
    # print("sel: {}, odd: {}".format(sel, odd))

    GPIO.setup(ADC_DIO, GPIO.OUT)
    GPIO.output(ADC_CS, 0)
    
    # Start bit
    GPIO.output(ADC_CLK, 0)
    GPIO.output(ADC_DIO, 1)
    time.sleep(0.000002)
    GPIO.output(ADC_CLK, 1)
    time.sleep(0.000002)

    # Single End mode
    GPIO.output(ADC_CLK, 0)
    GPIO.output(ADC_DIO, 1)
    time.sleep(0.000002)
    GPIO.output(ADC_CLK, 1)
    time.sleep(0.000002)

    # ODD
    GPIO.output(ADC_CLK, 0)
    GPIO.output(ADC_DIO, odd)
    time.sleep(0.000002)
    GPIO.output(ADC_CLK, 1)
    time.sleep(0.000002)

    # Select
    GPIO.output(ADC_CLK, 0)
    GPIO.output(ADC_DIO, sel)
    time.sleep(0.000002)
    GPIO.output(ADC_CLK, 1)

    time.sleep(0.000002)
    GPIO.output(ADC_CLK, 0)
    time.sleep(0.000002)

    # ODD
    # GPIO.output(ADC_CLK, 0)
    # GPIO.output(ADC_DIO, channel)
    # time.sleep(0.000002)
    # GPIO.output(ADC_CLK, 1)
    # GPIO.output(ADC_DIO, 1)
    # time.sleep(0.000002)
    # GPIO.output(ADC_CLK, 0)
    # GPIO.output(ADC_DIO, 1)
    # time.sleep(0.000002)

    dat1 = 0
    for i in range(0, 8):
        GPIO.output(ADC_CLK, 1);  time.sleep(0.000002)
        GPIO.output(ADC_CLK, 0);  time.sleep(0.000002)
        GPIO.setup(ADC_DIO, GPIO.IN)
        dat1 = dat1 << 1 | GPIO.input(ADC_DIO)  
    
    dat2 = 0
    for i in range(0, 8):
        dat2 = dat2 | GPIO.input(ADC_DIO) << i
        GPIO.output(ADC_CLK, 1);  time.sleep(0.000002)
        GPIO.output(ADC_CLK, 0);  time.sleep(0.000002)
    
    GPIO.output(ADC_CS, 1)
    GPIO.setup(ADC_DIO, GPIO.OUT)

    if dat1 == dat2:
        return dat1
    else:
        return 0

def getResult1():
    return getResult(1)


def loop():
    while True:
        for i in range(4):
            res = getResult(i)
            print ('res{} = {}'.format(i,res))
            time.sleep(0.1)
        time.sleep(1)

if __name__ == '__main__':		# Program start from here
    setup()
    try:
        loop()
    except KeyboardInterrupt:  	# When 'Ctrl+C' is pressed, the child program destroy() will be  executed.
        destroy()
```

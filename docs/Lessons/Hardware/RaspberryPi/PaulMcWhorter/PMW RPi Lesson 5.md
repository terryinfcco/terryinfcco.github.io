---
tags:
  - paulmcwhorter
  - raspberrypi
---

# 3. Paul McWhorter Lesson 5 Understanding Binary Numbers 
- Homework create 5 digit binary counter that can count from 0-31
```
import RPi.GPIO as GPIO  
import time  
GPIO.setmode(GPIO.BOARD)  
GPIO.setup(11, GPIO.OUT)  
GPIO.setup(13, GPIO.OUT)  
GPIO.setup(15, GPIO.OUT)  
GPIO.setup(10, GPIO.OUT)  
GPIO.setup(12, GPIO.OUT)  
  
for count in range(32):  
   print(count)  
   # I think I can manage bit zero easily  
   if (count % 2) == 1:  
       GPIO.output(11, True)  
   else:  
       GPIO.output(11, False)  
   # Now the second bit  
   if (count % 4 == 2) or (count % 4 == 3):  
       GPIO.output(13, True)  
   else:  
       GPIO.output(13, False)\  
   # Now the third bit  
   if (count % 8 >= 4) and (count % 8 <= 7):  
       GPIO.output(15, True)  
   else:  
       GPIO.output(15, False)  
   # Fourth Bit  
   if (count % 16 >= 8) and (count % 16 <= 15):  
       GPIO.output(10, True)  
   else:  
       GPIO.output(10, False)  
   # Fifth Bit  
   if (count % 32 >= 16) and (count % 32 <= 31):  
       GPIO.output(12, True)  
   else:  
       GPIO.output(12, False)       
   time.sleep(1)  
GPIO.cleanup()
```
## LESSON 9 - PWM to simulate analog outputs 
- Pulse Width Modulation 
- PWM turns Digital Port on and off rapidly to average a lower voltage than 3.3v. Works well for motor control 
- He hooked up an LED circuit to pin 37, 39 as gnd 
- Then python shell by typing python3
- import RPi.GPIO as GPIO
- GPIO.setmode (GPIO.BOARD) 
- GPIO.setup (37, GPIO.OUT) 
 - myPWM = GPIO.PWM (37,100) = 100 cycles per second. so 100 milliseconds 
 - myPWM.start(50) --> on half the time & off half (duty cycle)
 - myPWM.stop(50) → stop it. 
- myPWM.start(10) → on tenth brightness 
- myPWm.ChangeDutyCycle(75) ==> change Duty cycle without stopping, so 3.3V for 75ms, Øv for 25 ms. 
- PWMChangeFrequency(200)
- myPWM.stop()  -->at the end 
- GPIO.cleanup() 
Homework 2 push buttons- raise & lower led brightness use 8 steps, debounce like yesterday. 



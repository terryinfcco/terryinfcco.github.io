## Answer to lesson 9 Homework 
- Dimmable LED with 2 push buttons 
- You can PWM Duty cycle 0, but not 100 so 0-99 
- He started the LED at Duty Cycle 99 
- He reacts when Button goes from 0 to 1 
```
While True: 
	b1state = GPIO.input(b1) 
	b2state = GPI).input(b2)
		if b1stateOld == 0 and blState == 1:
			DC=DC-10 
	if b2StateOld == 0 and b2State == 1: 
		DC=DC+10 
	if DC > 99 
		DC = 99 
	if DC <0: 
		DC=O 
	myPWM.ChangeDutyCycle(DC) 
	b1StateOld = b1State 
	sleep(dt) 

```
- He changed freq to 1000 for cameras 
- Really need a non linear duty cycle = 10 to 20 big change but 20-80 can't see anything change
- To calculate how much to raise up & down 10 times use logarithms 
	`100 = a**10 `  => 100 after 10 button pushes 
- solve for a 
- `log 100 log a**10 `
- log 100 = 10 log a
- log 100/10 = log a  --> divide both sides by 10 
- log(a) = 2/10 
- 10 log(a) = 10**.2
- a = 10**.2
- a = 1.5849 

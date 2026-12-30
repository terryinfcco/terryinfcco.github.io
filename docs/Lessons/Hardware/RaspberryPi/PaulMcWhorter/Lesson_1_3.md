---
tags:
  - paulmcwhorter
  - raspberrypi
---

# 1. Paul McWhorter Raspberry Pi Lessons 1 - 3

## Lesson 1 - setting up the Raspberry Pi

	- I set up the pi400 with no desktop. 
	- I'm going to sshfs in and use VSCode to edit files
	
## Lesson 2 - Linux essentials
	- Shows change hostname using raspi-config
	- Prompt shows current directory.
	- Talks about directory structure - root, home, pi is his user.
	- Showed use of wildcards * 
	- pwd, cd, ls, apt install, sudo, apt remove, apt purge,
	- touch, rm, mv, mkdir (don't use spaces in folder names), 
	- cp, rmdir, rm -r, cat
	- nano - ctrl+o to write, ctrl+x to exit
## Lesson 3 - Python essentials
	- Use python3 
	- Python shell - quit() to exit 
	- Assignment statements,
	- print(), 
	- addition, subtraction, multiplication, division (answer is always a float), 
	- strings
	- lists = x=[5, 4, 3, 2, 1]. x[1] is 4. Use append to add to an array. 
	- 2d lists
	
``` python
x=`[[1, 2, 3], [4, 5, 6], [7,8 ,9],[10, 11, 12]]` 
# 1,2,3 is the first row, 4,5,6 is the 2nd row, etc.
# x[1] is second row so 4,5,6. x[1][1] is row 1 column 1 so 5.
```

	- Even more complicated is something like a picture with 
	- rows and columns of pixels where each pixel is an 
	- rgb value (i.e. 3 numbers)
	
``` python
pic = [
	[[1,2,3], [3,4,5], [6,7,7]],
	[[8, 9, 10], [11, 12, 13], [14, 15, 16]],
	[[17, 18, 19], [20, 21, 22], [23, 24, 25]]
	]
```

- Input command always returns string. If you want an integer you have to convert it.
- round function `print(round(x,2)` - round x to 2 places
- int and float functions
- if statement. Remember == for testing equality.
- Modulo - remainder use percent sign
- While loop
- For loop
	 

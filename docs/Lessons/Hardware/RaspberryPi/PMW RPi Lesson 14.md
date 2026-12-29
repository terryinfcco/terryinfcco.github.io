Vpython 
Different instructions for RPi buster
pip 3 install upython 
in Python3 shell 
```
from vpython import *
import numpy 
ball = sphere(radius = 2, color.red) 
myBox = box(color = color.blue, length = 3, width=2, height=1) 
# mouse wheel to zoom in or out 
# right mouse click to rotate box, 
120 
# Now modify last program (his code at toptechboy.com) add at top 
from vpython import * 
# before try stmt 
mySphere=sphere (color=color.white, radius=1) 
# after while True: 
rate(20) 
# and right before sleep stmt 
mySphere.color = vector(DCr/100, DCg/100, DCb/100) 
# Visual python wants colors in 0-1
# He changed divisor since LED brightens slower than Image on screen 
# Then he added a cylinder 
myCyl=cylinder(color.white, radius=1, axis=vector(0,1,0), length=2.5) 
# Move sphere up
,pos=vectorlo(0, 2.5, 0) 
# also have to put color in cylinder 
myCyl.color = vector(DCr/25, DCg/25, DCb/25)
# put disk under cylinder to look more like an led 
myBase = cylinder(color = color.white, radius=1.2, length=.25, axis=vector(0, 1, 0))
my Basecolor = vector (DCr/25, DCg/25, DCb/25) 
# Now put legs on the LED 
myLeg1 = box(size = vector (.1,6,.1),color=vector(.2,.2,.2), pos=vector (-.75, -3, 0)) 
```
- Homework - add 3 more legs to led 
- Didn't do this - he never got the KeyBoard interrupt working & the virtual LED didn't line up color wise 
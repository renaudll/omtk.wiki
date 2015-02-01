# omtk.libs.libFormula
libFormula is a lightweight programming language that parse math formulas to utility nodes. 
This is usefull for quickly rig complex mathematical formula in a easy-to-read fashion.
The syntax of libFormula try to always be compatible with [WolfgramAlpha](http://www.wolframalpha.com/).


## Example: Creating a bell-curve squash
([see on WolfgramAlpha](http://www.wolframalpha.com/input/?i=1+%2F+%28e%5E%28x%5E2%29))
```
# ex: creating a bell-curve type squash 
import pymel.core as pymel
import math
from omtk.libs import libFormula
loc, locs = pymel.polySphere()
stretch = loc.sy
squash = libFormula.parse("1 / (e^(x^2))", e=math.e, x=stretch)
pymel.connectAttr(squash, loc.sx)
pymel.connectAttr(squash, loc.sz)
```

##What are the supported operators?
* addition (+)
* substraction (-)
* multiplication (*)
* division (/)
* power (^)
* distance (~)
Note that we still need to support boolean operators.

##Do libFormula respect the priority of operations
Yes

##Can I use libFormula to convert MEL expression
Not for now, but it's a must-have feature.

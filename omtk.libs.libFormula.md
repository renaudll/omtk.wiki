# omtk.libs.libFormula
libFormula is a lightweight programming language that parse math formulas to utility nodes. 
This is usefull for quickly rig complex mathematical formula in a easy-to-read fashion.
The syntax of libFormula try to always be compatible with [WolfgramAlpha](http://www.wolframalpha.com/).


## Example 1: Creating a bell-curve squash
([see on WolfgramAlpha](http://www.wolframalpha.com/input/?i=1+%2F+%28e%5E%28x%5E2%29))
```
# ex: creating a bell-curve type squash 
import pymel.core as pymel
from omtk.libs import libFormula
loc, locs = pymel.polySphere()
stretch = loc.sy
squash = libFormula.parse("1 / (e^(x^2))", x=stretch)
pymel.connectAttr(squash, loc.sx)
pymel.connectAttr(squash, loc.sz)
```

## Example 2: Creating a bell-curve squash on multiples nodes
([see on WolfgramAlpha](http://www.wolframalpha.com/input/?i=%281%2F%28e%5E%28x%5E2%29%29%29))
```
import pymel.core as pymel
from omtk.libs import libFormula

root = pymel.createNode('transform', name='root')
pymel.addAttr(root, longName='amount', defaultValue=1.0, k=True); attAmount = root.attr('amount')
pymel.addAttr(root, longName='shape', defaultValue=math.e, k=True); attShape = root.attr('shape')
pymel.addAttr(root, longName='offset', defaultValue=0.0, k=True); attOffset = root.attr('offset')
attInput = libFormula.parse("amount^2", amount=attAmount)
step_size = 1
for i in range(0, 100, step_size):
    cyl, make = pymel.cylinder()
    cyl.rz.set(90)
    cyl.ty.set(i+step_size/2)
    make.heightRatio.set(step_size)
    attSquash = libFormula.parse("amount^(1/(shape^((x+offset)^2)))", x=(i-50)/50.0, amount=attInput, shape=attShape, offset=attOffset)
    pymel.connectAttr(attSquash, cyl.sy)
    pymel.connectAttr(attSquash, cyl.sz)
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

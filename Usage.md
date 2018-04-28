# omtk.rigging.autorig

An node-base autorig that store itself in a network of maya nodes.

Note that this functionality is broken in OMTK2 as focus is put on the NodeGraph.

## Example: creating a basic biped rig
```
from pymel import core as pymel
from omtk.rigging import autorig
rig = autorig.create()
rig.AddPart(autorig.Arm(pymel.ls('jnt_arm_l_*')))
rig.AddPart(autorig.Arm(pymel.ls('jnt_arm_r_*')))
rig.AddPart(autorig.FK(pymel.ls('jnt_spine')))
rig.AddPart(autorig.FK(pymel.ls('jnt_chest')))
rig.AddPart(autorig.FK(pymel.ls('jnt_neck')))
rig.AddPart(autorig.FK(pymel.ls('jnt_head')))
rig.Build()
````

## Example: Building & Unbuilding an existing setup
```
from omtk.rigging import autorig
rig = autorig.find_one()
rig.build()
rig.unbuild()
```
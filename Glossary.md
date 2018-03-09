Here are some terms that you may encounter when using omtk.

Avar
----
A compound attribute dedicated to an object "Animation Variables".

For more informations, read [The Art of Moving Points by Brian Tindall](http://www.hippydrome.com/).


AvarLogic
---------
A compound representing the relationship between an [Avar](#Avar) and it's transform. transform.

Bind Pose
---------
Rig influences initial matrix before any component.

Controller
----------
Maya object used by animators to feed values into the Rig.

ControllerLogic
---------------
Maya logic determining the original matrix of a controller before any animation.

Component
---------
A group of Maya nodes encapsulated between an input and an output node.

A Component is designed for reuse in mind and is generally accompagned of some simple meadata.

Component Definition
--------------------
Metadata associated with a published Component. This allow us to assign to a compound a unique id and do version control on it.  

Guide
-----
Maya object taht help define a bind pose.

Influence
---------
Any Maya object drivin a deformer.

Metadata
--------
JSON-compatible data embeded in a Maya object.
Generally handled by [libSerialization](omtk.libs.libSerialization).

Module
------
Entity handling the creation of a compound and various external parts like controllers, influences, guides.

Nomenclature
------------
TODO

Rig
---
Aggregation of component, controllers, influences, deformers and meshes.
Used by the animators.


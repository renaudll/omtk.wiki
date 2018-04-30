[[images/screenshot.png]]

# Description

OMTK stands for Open Maya Toolkit.
It is a generic tool that aid in compound-oriented rigging.
Use the built-in compounds or write your own!

OMTK2 is the second iteration of a modular rigging framework. 
OMTK1 goal was to build and unbuild parts of a rig in a non-destructive way.
This worked well, however it put all the efforts in coding instead of rigging.
For example, a prototype needed to be scripted to be usable by the system.

OMTK2 fix this by using a more procedural approach. Instead using metadata to define the state of a rig, it use built-in functionality in Maya (namespaces) to represent a complex network of nodes as a single node with a public interface. All you need is a namespace, an "in" and an "out" node.

This encapsulation workflow allow would rigger to take a prototype, define it's public interface and reuse it immediately. Combined with a publishing and update mecanism, this create a powerfull workflow similar to XSI ICE Compounds, Fabric Engine Subgraphs or Houdini Digital Assets. This workflow empower rigging and remove the need of scripting everything.

There's also an unexpected advantage when working this way. Since the only information that exit the node are simple attribute datatypes (matrices), riggers can use all the tools they know like constraints while still having non-uniform scaling support for free since at the end everything is matrices.

# Status

OMTK2 is a proof of concept and is not suitable for production use. 

However OMTK was used in production for some time and is safe to use until OMTK2 reach maturity.

# Contributing

If you have any questions about the system or are interested to contribute, do not hesitate to contact me at sigmao[at]gmail[dot]com.

# Installation

Fork and clone the repository using git.

    git clone git@github.com:renaudll/omtk.git
    git checkout omtk2

Add the python folder inside your PYTHONPATH.

    import sys
    sys.path.append('{omtk}/python'}

# Initialization

    import omtk

If you change a .py file you can reload with:

    omtk.reload_()

If you change a .ui file you can rebuild them with:

    omtk.build_ui_files()


# Usage

To display the main ui (broken atm)

    omtk.show()

To display the node editor only

    omtk.run_macro('show_node_editor')

# Testing

You can run OMTK unit-tests through maya python interpreter.

    mayapy omtk/tests/run.py
    
[[images/run_tests.png]]

# Understanding

OMTK is built around the concept of Compound, Module, Nomenclature and Rig.
See the sub wikis for more information.

# Recommendations

- Use tab or middle-mouse drag to add node to the view.
- Keep animation controllers and influences outside of the compound.
- All joints should point toward the X axis and have Z as their up axis. (This give the best result with the default XYZ axis order)
- The character should look toward the positive Z axis. 
- All nodes and attributes created in a Maya scene are in camelCase for better integration in Maya.

# Credits

Omtk depend or is bundled with multiple small projects, check them out!

- [pymel](https://github.com/LumaPictures/pymel) by LumaPictures
- [libSerialization](https://github.com/renaudll/libSerialization) by renaudll, for metadata storage
- omtk.libs.libFormula by renaudll, for fancy utility node generation
- [Qt.py](https://github.com/mottosso/Qt.py) by mottoso
- [pyflowgraph](https://github.com/EricTRocks/pyflowgraph) by EricTRocks

# Bugs

Report directly on GitHub, pull requests are welcome!
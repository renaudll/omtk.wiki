OMTK stands for Open Maya Toolkit.
The goal of the project is to provide a tool that aid in component-oriented rigging.
Under a flexible MIT license, use the built-in rig definitions or write your own!

[[images/screenshot.png]]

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

To display the main ui

    omtk.show()

To display the node editor

    omtk.run_macro('show_node_editor')

# Testing

You can run OMTK unit-tests through maya python interpreter.

    mayapy omtk/tests/run.py
    
[[images/run_tests.png]]

# Understanding

OMTK is built around the concept of Compound, Module, Nomenclature and Rig.
See the sub wikis for more information.

# Recommendations

Use middle-mouse drag to instantiate component in your scene.

The following rules simplify the implementation of the system and must be respected for Omtk to work properly.

- All influences are in a separated hierarchy.
- All joints point toward the X axis, Z is their up axis. This mean the roll axis is always x and the primary axis is z. 
- The character should look toward the positive Z axis. 
- Feets orientation and straight, always.
- All python code should respect the PEP8 standards.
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
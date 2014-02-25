Omtk is a suite of production pipeline tools for maya.
The goal of the project is to build pythonic solutions to maya tasks that aren't intrusive to other pipelines.

### rigging.autorig
An node-base autorig that store itself in a network of maya nodes.

### libs.libSerialization
A set of tools that serialize/deserialize python objects in various formats (maya nodes, json, yaml, xml, etc)

### Todo:
- libSerialization: Implement unique id to link to original python object.
- libSerialization: Implement 'update' method to prevent re-serializing everything (dirtybit?)
- libSerialization: Add export method for json, yaml and xml
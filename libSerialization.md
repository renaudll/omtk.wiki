# from omtk.libs import libSerialization

libSerialization allow any python data (including objects) to be serialized in various ways.
This is possible via a process that convert the data back and forth in a simpler format.

* export_network
* import_network
* export_json
* export_json_file
* import_json
* import json_file
* export_yaml
* export_yaml_file
* import_yaml
* import_yaml_file

## How to use libSerialization
```
from omtk.libs import libSerialization
from omtk.rigging import autorig
rig = autorig.create() # Create a python object

# Serialize & Deserialize via json and yaml
libSerialization.export_json_file(rig, '/tmp/rig.json')
rig = libSerialization.import_json_file('/tmp/rig.json')
libSerialization.export_yaml_file(rig, '/tmp/rig.yml')
rig = libSerialization.import_yaml_file('/tmp/rig.yml')

# Serialize & Deserialize via maya networks
network = libSerialization.export_network()
rig = libSerialization.import_network(network)
```
# from omtk.libs import libSerialization

libSerialization allow any python data (including objects) to be serialized in various ways.
This is possible via a process that convert the data back and forth in a simpler format.

* exportToBasicData
* importFromBasicData
* exportToNetwork
* importFromNetwork
* exportToJson
* importFromJson
* exportToJsonFile
* importFromJsonFile
* exportToYaml
* importFromYaml
* exportToYamlFile
* importFromYamlFile

## How to use libSerialization
```
from omtk.libs import libSerialization
from omtk.rigging import autorig
rig = autorig.create() # Create a python object

# Serialize & Deserialize via json and yaml
libSerialization.exportToJsonFile(rig, '/tmp/rig.json')
rig = libSerialization.importFromJsonFile('/tmp/rig.json')
libSerialization.exportToYamlFile(rig, '/tmp/rig.yml')
rig = libSerialization.importFromYamlFile('/tmp/rig.yml')

# Serialize & Deserialize via maya networks
network = libSerialization.exportToNetwork()
rig = libSerialization.importFromNetwork(network)
```
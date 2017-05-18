This module contains methods for visualization. In essence, this module implements a top-level behavior, which is to associate a sensor registered with the FIWARE server and a local graphical representation.

# File: sensorviz.js
# Requires: sensorfetch.js

Currently, there is only a single visualization method which renders a teapot mesh, and associates it with a sensor so that when clicked, an HTML element will be populated with the information the sensor has currently gathered. 

The function **SensorViz** takes four arguments.
* The name of the div within an XML3D environment which the sensor should be inserted. This is most likely a group node.
* A cartesian location in 3D space. Note, not in longitude and latitude format.
* The ID of the sensor as registered in FIWARE.
* The frequency the sensor should poll for new data, in seconds. 

Example JavaScript:
```js
SensorViz("scene", {x: 1000, y: 0, z: 0}, "EnviormentalSensor_Sokigo1", 50);
SensorViz("scene", {x: -1000, y: 0, z: 0}, "Sokigo_spatial", 50);
SensorViz("scene", {x: 0, y: 0, z: -1000}, "EnviormentalSensor_S0", 50);
SensorViz("scene", {x: 0, y: 0, z: 1000}, "EnviormentalSensor_S1", 50);
```
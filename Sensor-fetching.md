The SenseSmart Region toolkit provides a quick and simple way to get sensor data from the FIWARE backend. The functions written in italics are currently just stubs, and thus don't do anything. 

# File: sensorfetch.js


FetchX - Fetches sensors based on different criteria.
* FetchAllSensors - Just retrieves all sensors, beware, this can be a quite costly operation if the amount of sensors is really big.
* FetchSensor - Fetches a single sensor 
* FetchSensors - Same as above, but fetches a set of sensors
* _FetchSensorsBox_ - Fetches sensors in an area as denoted by a bounding box, with a min-point (lower left corner) and a max-point (upper right corner). 
* _FetchSensorsRadius_ - Fetches sensors from a point with a given radius.

Example JavaScript:

```js
// fetch single sensor
FetchSensor("Sokigo_spatial", [], function(json) { alert(json.contextResponses[0].contextElement.attributes) };

// fetch a bunch of sensors
FetchSensors(["Sokigo_spatial", "EnviormentalSensor_S0"], [], function(json) { alert(json.contextResponses[0].contextElement.attributes) };

// fetch single sensor but only NH3 readings
FetchSensor("Sokigo_spatial", ["NH3"], function(json) { alert(json.contextResponses[0].contextElement.attributes) };
```
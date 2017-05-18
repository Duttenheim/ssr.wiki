The SenseSmart Region toolkit provides a quick and simple way to get sensor data from the FIWARE backend. The functions written in italics are currently just stubs, and thus don't do anything. 

# File: sensorfetch.js


FetchX - Fetches sensors based on different criteria.
* FetchAllSensors - Just retrieves all sensors, beware, this can be a quite costly operation if the amount of sensors is really big.
* FetchSensor - Fetches a single sensor 
* FetchSensors - Same as above, but fetches a set of sensors
* _FetchSensorsBox_ - Fetches sensors in an area as denoted by a bounding box, with a min-point (lower left corner) and a max-point (upper right corner). 
* _FetchSensorsRadius_ - Fetches sensors from a point with a given radius.


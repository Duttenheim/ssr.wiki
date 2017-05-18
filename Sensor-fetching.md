The SenseSmart Region toolkit provides a quick and simple way to get sensor data from the FiWare backend.

# File: sensorfetch.js


FetchX - Fetches sensors based on different criteria.
* FetchAllSensors - Just retrieves all sensors, beware, this can be a quite costly operation if the amount of sensors is really big.
* FetchSensor - Fetches a single sensor 
* FetchSensors - Same as above, but fetches a set of sensors
* <span style="text-color:red">_FetchSensorsBox_</span> - Fetches sensors in an area as denoted by a bounding box, with a min-point (lower left corner) and a max-point (upper right corner). 
* <span style="color:red">_FetchSensorsRadius_</span> - Fetches sensors from a point with a given radius.
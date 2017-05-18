Welcome to the SenseSmart Region wiki!

To get started with the SenseSmart Region toolkit, there are just a few functions you need to be aware of. This documentation will assume you have some understanding about XML3D, but the examples at the end will illustrate how to bind the 3D scene to your code. 

FetchX - Fetches sensors based on different criteria.
* FetchAllSensors - Just retrieves all sensors, beware, this can be a quite costly operation if the amount of sensors is really big.
* FetchSensor - Fetches a single sensor 
* FetchSensors - Same as above, but fetches a set of sensors

SensorViz - Visualize a sensor using a basic 3D object. 

The Device class. This class binds your device inputs, like orientation, movement and location service to be used by the application. All functions below work on an instance of the Device class.
* BindToCamera - Binds the devices orientation and movement to a camera transform defined in the XML3D scene.
* TrackLocation - Continuously calls a function whenever your location service determines you have moved.  


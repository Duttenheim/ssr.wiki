Welcome to the SenseSmart Region wiki!

To get started with the SenseSmart Region toolkit, there are just a few functions you need to be aware of. This documentation will assume you have some understanding about XML3D, but the examples at the end will illustrate how to bind the 3D scene to your code. 

For a complete tutorial, go here [[Тutorial]].

The toolkit is split into several parts, none of which are dependent on each other but can be used as modules as required. These modules are:

* [[Device]] - Grabs your device inputs (gyro and location service) and is able to then bind it to a 3D scene.
* [[Sensor fetching]] - Implements a set of functions to fetch sensor data from the FIWARE server.
* [[Camera]] - Grabs your device camera(s) and allows for switching between them.
* [[SensorViz]] - Implements a set of visualizations to be used either as an example to build upon, or to use directly.
* [[QR]] - Implements a QR barcode reader using a camera.
* [[Fullscreen]] - Wraps fullscreen behavior for different browsers. 
* [[Utilities]] - Contains some helper functions which are not necessarily related to any major function, but just useful to have.
* [[Index page and main.js]] - An example implementation using all of the above.

The index.html file, which is in the project root, can be used as an example to get started with. Primarily, it sets up a simple [XML3D](https://github.com/xml3d/xml3d.js) scene, and loads the js/main.js script file. The main.js is the JavaScript entry point for the example. 
The index page and main.js provide an example, and a test suite for everything related to this project. Please refer to it for help on fitting everything together.

# File: main.js

This script runs after the index page is loaded (i.e, it is loaded at the end). This file sets up Google Maps to display the location service, which is what GMap, GMe and SetupGMap() is for.

The main content of the code is executed when the window is loaded. The code loads all sensors using the **FetchAllSensors** function, but does nothing with the output. Then it fetches 4 sensors hard-coded, using the high-level stuff provided in viz.js. **SensorViz** does this for us. The idea is for end-user developers to implement their own **SensorViz**. Then, the camera is started using **CameraStartup**, after which we immediately start the capturing with **InitiateCapture**. To start being able to handle device orientation and other fun things, we create a device. We also add an event listener which makes sure that whenever the map is shown, or the page is resized, that the map is recentered on the devices location. Then, we bind the device to the camera in the XML3D scene (later) with **BindToCamera**. Then, we setup the tracking using **TrackLocation**. Then, we setup the QR reader, and add a listener which listens to the single character 'p' (short for position, very short in fact), with **AddListener**. 

# File: index.html

The HTML document consists of two sub-pages, one which is to be shown when in portrait mode and one in landscape mode. The Device class handles which div is shown.

## Portrait
In portrait mode, there is a drop-down select box for the camera. It contains a video playing, which attempts to capture the back camera on mobile devices, but is not mandatory if none such exist (PCs, for example). There is also an overlay div which is used to present messages, which is only used for the "Position acquired" notification, but there can be plenty more uses. Last is the XML3D scene, for good reason. That is because it should receive all input events.

## Landscape
In this mode we only show Google Maps, and disable the QR reading and the camera.

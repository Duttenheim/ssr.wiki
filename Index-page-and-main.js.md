The index page and main.js provide an example, and a test suite for everything related to this project. Please refer to it for help on fitting everything together.

# File: main.js

This script runs after the index page is loaded (i.e, it is loaded at the end). This file sets up Google Maps to display the location service, which is what GMap, GMe and SetupGMap() is for.

The main content of the code is executed when the window is loaded. The first thing that's done is creating the shader program used for rendering a billboard. This is related to the **SensorVizBillboard** function, and is required for it to work. We start using the camera using **CameraStartup**, initiate a QR recognizer and initiate capturing the camera pixels using **InitiateCapture**. We then create a **Device** object responsible for handling the device sensors, and bind the two different page modes to it. That is, in portrait mode, we use the camera to do AR visualization of sensors, and in landscape mode we show our location on a map. We then bind the device to the 3D camera, such that when we move around, the 3D world moves with us. The device is then told to start looking for its position using **TrackLocation**, and when a new position is retrieved a new sensor is created with **SensorVizBillboard**. Lastly, the QR recognizer is told to start listening for QR codes beginning with 'p', which are assumed to be QR codes containing a physical latitude and longitude location for said code. 

# File: index.html

The HTML document consists of two sub-pages, one which is to be shown when in portrait mode and one in landscape mode. The Device class handles which div is shown.

## Portrait
In portrait mode, there is a drop-down select box for the camera. It contains a video playing, which attempts to capture the back camera on mobile devices, but is not mandatory if none such exist (PCs, for example). There is also an overlay div which is used to present messages, which is only used for the "Position acquired" notification, but there can be plenty more uses. Last is the XML3D scene, for good reason. That is because it should receive all input events.

## Landscape
In this mode we only show Google Maps, and disable the QR reading and the camera.

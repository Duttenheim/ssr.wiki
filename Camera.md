This class implements a simple way to fetch and select cameras on your device. It also tries to be clever and select any camera with the word 'back' in it, so as to automatically chose your backfacing camera.

# File: camera.js

The camera is not a class, but perhaps it should be. The camera can setup video capture to a  \<video\> element in the page. Also, the pixel values can be captured, which requires an initiation. After that, it can be started and stopped without any issues:

* CameraStartup - Starts the camera capture.
* InitiateCapture - Begins reading pixel values from the camera. Instagram filters anyone?
* StartCapture - Actually begins the capturing initiated by InitiateCapture.
* StopCapture - Stops capturing the video.

This file only has one function to start the camera, called **CameraStartup**, and takes three arguments.
* The name of a ``<select>`` div used as a drop-down list for the camera devices.
* The name of the div used to be used for displaying the camera feed.
* An error function to call if something goes wrong when fetching camera devices. 

Example JavaScript:

```js
CameraStartup("video-select", "video", function(err) { alert(err); });
```

In addition, there is another function called InitiateCapture, which takes a callback function as argument. The callback will be called each time the camera has presented a new frame, and will provide that function with the raw pixel data. In theory, this can be applied to any video element.

Example JavaScript:

```js
InitiateCapture(function(data) { /* Start image for QR codes... */} );
```

However, this only sets up the context for the camera. You can start and stop the capture at your own leisure, using.

Example JavaScript:

```js
StartCapture(); // starts capture
StopCapture();  // stop capture
```

Example HTML:
```html
<select id="video-select"></select>
<video autoplay id="video"></video>
```

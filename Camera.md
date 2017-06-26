This class implements a simple way to fetch and select cameras on your device. It also tries to be clever and select any camera with the word 'back' in it, so as to automatically chose your backfacing camera.

# File: camera.js

This file only has one function to start the camera, called **CameraStartup**, and takes three arguments.
* The name of a ``<select>`` div used as a drop-down list for the camera devices.
* The name of the div used to be used for displaying the camera feed.
* An error function to call if something goes wrong when fetching camera devices. 

Example JavaScript:

```js
CameraStartup("video-select", "video", function(err) { alert(err); });
```

In addition, there is another function called ReadPixelsStartup, which takes a callback function as argument. The callback will be called each time the camera has presented a new frame, and will provide that function with the raw pixel data. In theory, this can be applied to any video element.

Example JavaScript:

```js
ReadPixelsStartup(function(data) { /* Start image for QR codes... */} );
```

Example HTML:
```html
<select id="video-select"></select>
<video autoplay id="video"></video>
```

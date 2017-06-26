The QR scanner takes pixels (in RGBA) and searches for a 2D barcode (QR code). Since images are updated more than once, the QR scanner has an update function which must be called each time a frame is to be processed. In addition, the QR class provides a neat callback function, where an identifying string can be associated with a certain loader. This string takes on the following format:

```html
<key>;<arg>:<value>;<arg>:<value>;...
``` 

An example string can look like this:

```p;long:130;lat:240```

# File: qr.js

Constructor takes the name of the <video> tag used to scan for QR codes.

Example JavaScript:
```js
var qr = new QR("video");
```

Simple, now to update the QR with some fresh pixels, we use the ReadPixelsStartup callback in the camera.js class.

Example JavaScript:

```js
InitiateCapture(function(data) { qr.Update(data); }, 1000);
```

This will start reading for QR codes every 1000 ms (1 seconds). Now, to get a specific callback for, for example positions as in the example QR code listed above, we have to add a listener with the AddListener method.

Example JavaScript:

```js
qr.AddListener("p", function(pos) { /* pos will be split by ';' ["long:130", "lat:240"] */});
```

The only thing the QR code requires is to begin with the letter "p", and the appropriate function will execute. 
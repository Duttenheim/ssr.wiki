There are also some utilities included within the SenseSmart Region toolkit. These tools might be useful for further development of services.

# File: util.js

* ConvertToWorldCoordinate - Takes in longitude, latitude and altitude as a json object, and converts it to Cartesian 3D coordinates.
* String format - Extends the built-in String type to allow for a C-style-ish string formatting.
* ConvertOrientationToQuaternion - Converts the device orientation alpha, beta and gamma to a quaternion which can be used as a 3D orientation (rotation) representation.

Example JavaScript:

```js
// Convert lon-lat-alt to 3D
var cart = ConvertToWorldCoordinate({lon: 45, lat: 45, alt: 10});

// String formatting!
"{0} is bigger than {1}".format(5, 3); // output: "5 is bigger than 3".

// Convert device orientation to quaternion (note, does not compensate for the fact that device orientation assumes the device is lying flat on a surface, such that the Z axis points up, and not forward...
var arr = ConvertOrientationToQuaternion(dev.alpha, dev.beta, dev.gamma);
var quat = new XML3D.Quat(arr[0], arr[1], arr[2], arr[3]);

// rotate 90 degrees around X such that the quat properly maps to 3D space for XML3D
var rotX = new XML3D.Quat().rotateX(Math.PI/2);
quat = rot.mul(quat);
quat = quat.normalize();

```
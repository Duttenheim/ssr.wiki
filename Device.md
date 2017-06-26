The Device class. This class binds your device inputs, like orientation, movement and location service to be used by the application. All functions below work on an instance of the Device class.

# File: device.js

The constructor takes two arguments, both of which are the names of the HTML divs that should be shown when the device is in portrait and landscape mode, respectively. 

* BindToCamera - Binds the devices orientation and movement to a camera transform defined in the XML3D scene.
* TrackLocation - Continuously calls a function whenever your location service determines you have moved.  
* StopLocation - Stops looking for your position.
* ForceLocation - Provide the device with a latitude and longitude coordinate system, which triggers the TrackLocation callback.

Example JavaScript:
```js
var Map = new google.maps.Map( ... );
var Me = new google.maps.Marker( ... );

var dev = new Device("camera-mode", "map-mode");
dev.BindToCamera("cameraTransform");

dev.TrackLocation(function(position)
{
    var latlong = new google.maps.LatLng(position.coords.latitude, position.coords.longitude);
    Me.setPosition(latlong);
    Map.setCenter(latlong);
});
```

Example HTML:
```html
<div id="camera-mode">
    <!-- Some AR thing, such as an XML3D scene, goes here! -->
    <xml3d>
        <transform id="cameraTransform"></transform>
    </xml3d>
</div>
<div id="map-mode">
    <!-- Something cool with Google maps goes here -->
</div>
```
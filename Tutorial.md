# Getting started!
First of all, since this project is entirely in the web, you first need to install a web server to host the page. 

To do this, there are several guides depending on your operating system:

[Linux Apache Setup](https://www.digitalocean.com/community/tutorials/how-to-configure-the-apache-web-server-on-an-ubuntu-or-debian-vps)

[macOS Apache Setup](https://medium.com/@JohnFoderaro/how-to-set-up-apache-in-macos-sierra-10-12-bca5a5dfffba)

[Windows Apache Setup](https://www.znetlive.com/blog/how-to-install-apache-php-and-mysql-on-windows-10-machine/)

We recommend using either macOS or Linux, since they come with a web server pre-packaged. You should now be able to visit your own web page by typing 127.0.0.1 in your web browser. The text should be "It works!".

# HTTPS
The next step is enabling HTTPS for apache. This is required because in order to get access to the web camera, the browser has to establish a secure connection with the web server. 

[Enable SSL on Apache](http://files.zend.com/help/Zend-Server/content/enabling_ssl_apache.htm)

You might also want to generate your own SSL certificates and private keys for added security.

[SSL certificate and key generation tutorial](https://www.digitalocean.com/community/tutorials/openssl-essentials-working-with-ssl-certificates-private-keys-and-csrs)

If you can host your code on some external HTTPS server that works fine too.

# Adding the library
So now you have a working secure web server! That's great! Now, the next step is to clone this git project and put it where your web server looks for pages. You can either keep with the standard folders or change them, by simply modifying the <b>DocumentRoot</b> directive in the apache configuration. 

When you know where your web server looks for the web page, copy the contents of this page to that folder. Automatically, the web server will try to find a HTML-extended file (.html) which is called index, and this project provides such an example. 

# Creating your first app using SSR
I am going to assume some familiarity with JavaScript since the bulk of this project is written in that language. You might want to look at the subjects at [[Home]] for a more detailed explanation of the modules provided in this project. For starters, we require some basic HTML page to display content on. So let's start with that.

```html
<html>

<head>

    <meta charset="utf-8">
    <meta http-equiv='cache-control' content='no-cache'>
    <meta http-equiv='expires' content='0'>
    <meta http-equiv='pragma' content='no-cache'>

    <title>SSR Augmented Reality demo</title>
    <script src="ext/xml3d.js"></script>
    <script src="ext/camera.js"></script>
    <script src="ext/gyronorm.complete.min.js"></script>
    <script src="ext/zxing.js"></script>
    
    <script src="js/util.js"></script>
    <script src="js/sensorfetch.js"></script>
    <script src="js/sensorviz.js"></script>
    <script src="js/device.js"></script>
    <script src="js/camera.js"></script>
    <script src="js/qr.js"></script>
    <script src="js/fullscreen.js"></script>
    <link rel="stylesheet" href="css/main.css" />
</head>
```

This will load all the essential functions from both external libraries as well as project libraries so that they may be used.

```html
<body style="background-color: rgba(0, 0, 0, 0.5)" id="body">
    <div id="camera-mode" style="width:100vw; height:100vh;">
    </div>
    <div id="map-mode" style="width:100vw; height:100vh;">
    </div>
```

We define the web page contents as such:
* A div called 'camera-mode' which is to be used when the camera is in portrait.
* A div called 'map-mode' which is used when the camera is in landscape.

Okay, these can now be switched between, and I will show later on how the code can use the device orientation to swap which of these will be shown!

The first thing we might want to add to the camera-mode div is some video to display what the camera sees! So let's do that!

```html
    <div id="camera-mode" style="width:100vw; height:100vh;">
        <video autoplay style="width: 100%; height:100%; position:absolute" id="video"></video>
    </div>
```

When we eventually click on a sensor, it can be a good idea to present the data it uses somehow. A very rudimentary implementation would just put all the data in an element. The <i>SensorViz</i> and <i>SensorVizBillboard</i> example visualizers assume there is an element called 'sensor' somewhere in the document, so let's add that!

```html
    <p id="sensor" class="sensor-message">
        [[No sensor selected]]
    </p>
```

Now we might have several different cameras on our device, so let's also create a camera selection box such that we can chose which camera to use.

```html
    <div id="camera-mode" style="width:100vw; height:100vh;">
        <div>
            Cameras:
            <select id="video-select">
            </select>
        </div>
        <video autoplay style="width: 100%; height:100%; position:absolute" id="video"></video>
    </div>
```

Don't worry about how the video and select elements communicate right now, it is all handled by the same function later!

It's important for the libraries to have access to the camera selection element, however if you want to hide it and manage the camera selection through a button, you can set the CSS display attribute to ```html style="display:hidden"```. 

No AR app is complete with out the A-part! So we must also add to this div a 3D scene, which xml3d provides for us.

```html
    <div id="camera-mode" style="width:100vw; height:100vh;">
        <video autoplay style="width: 100%; height:100%; position:absolute" id="video"></video>

        <xml3d style="width: 100%; height:100%; opacity: 0.75" id="x3d">
            <material id="orange" model="urn:xml3d:material:phong">
                <float3 name="diffuseColor" >1 0.5 0</float3>
                <float name="ambientIntensity" >0.5</float>
            </material>

            <transform id="cameraTransform" translation="0 0 0"></transform>
            <view transform="#cameraTransform" id="view"></view>
            
            <light id="light1" model="urn:xml3d:light:directional" >
                <float3 name="intensity" >1 1 1</float3>
            </light>
            <group id="scene" material="#orange">
            </group>
        </xml3d>
    </div>
```

This creates an XML3D scene with the following items:
* An orange material used to put some color on the objects. It has a static set of variables, but these can be changed in the code too.
* A transformation used to position the viewer within the virtual space. This can be bound to the camera device later.
* A light source which provides some light in the scene, and makes everything appear not as flat.
* A group, which will contain the visual representation of our sensors later. Note the name 'scene' here.

[XML3D Tutorials](https://github.com/xml3d/xml3d.js/wiki)

# Using the library
So now we have a home page which is supposed to display a 3D scene and video when the phone is in portrait mode, and nothing when it goes to landscape. Let's keep landscape clear for now and focus on portrait. 

The first thing we want to do before we do anything is to create a 'main' file, which will act as the entry point for the code we want to run. So let's finish the HTML page by adding this:

```html
    <script src="js/main.js"></script>
</body>

</html>
```

To the bottom of the page. Notice how we close the body and html tag now, which means we are done here. This will cause the main.js script to run after the page is processed by the browser, however it does not guarantee the page is loaded yet. So the first thing we want to do in main.js is the following

```js
window.addEventListener("load", function()
{
    // add code here
});
```

## Sensor visualization
The first thing we might want to do is to add a sensor, so let's do it! The function [[SensorViz]] is a stub implementation which creates a sensor at some position which can also be clicked on to retrieve it's information. But let's say we want to add four sensors (static), then we write:

```js
window.addEventListener("load", function()
{
    SensorViz("scene", {x: 1000, y: 0, z: 0}, "EnviormentalSensor_Sokigo1", 50);
    SensorViz("scene", {x: -1000, y: 0, z: 0}, "Sokigo_spatial", 50);
    SensorViz("scene", {x: 0, y: 0, z: -1000}, "EnviormentalSensor_S0", 50);
    SensorViz("scene", {x: 0, y: 0, z: 1000}, "EnviormentalSensor_S1", 50);
});
```

This will add 4 sensors, and if you remember the group-node in XML3D called 'scene', you might notice that we insert these objects into that group node. Each sensor here also requires a 3D position which is provided, and a name which is used to fetch its data from FIWARE. SensorViz is very high-level, so it allows for us to quickly setup a sensor, however it's also easy to do it yourself using [[Sensor fetching]]. We also set a poll rate of 50 which suggests the sensors should be updated once every 50 seconds. A more dynamic way of doing the above using [[Sensor fetching]] could be:

```js
window.addEventListener("load", function()
{
    FetchAllSensors(function(json)
    {
        SensorViz("scene", json.pos, json.name, 50);        
    });
});
```

## Camera setup
We might want to use the camera too! Until now, we have only created a <video> div but we have yet to enable it. This is easily done using the functions provided in [[Camera]].

```js
window.addEventListener("load", function()
{
    SensorViz("scene", {x: 1000, y: 0, z: 0}, "EnviormentalSensor_Sokigo1", 50);
    SensorViz("scene", {x: -1000, y: 0, z: 0}, "Sokigo_spatial", 50);
    SensorViz("scene", {x: 0, y: 0, z: -1000}, "EnviormentalSensor_S0", 50);
    SensorViz("scene", {x: 0, y: 0, z: 1000}, "EnviormentalSensor_S1", 50);

    CameraStartup("video-select", "video", function(err) {alert(err);});
});
```

This starts the camera using video-select, which is supposed to be a \<select\> element of camera elements (can be hidden) and the \<div\> where we want to output the video. If no camera exists or is denied or failed, the callback function will just present an error box for us. 

## Device management
Now, the next step is to handle device orientation such that we can switch contents easily. We do that by creating a [[Device]] object this time. 

```js
window.addEventListener("load", function()
{
    SensorViz("scene", {x: 1000, y: 0, z: 0}, "EnviormentalSensor_Sokigo1", 50);
    SensorViz("scene", {x: -1000, y: 0, z: 0}, "Sokigo_spatial", 50);
    SensorViz("scene", {x: 0, y: 0, z: -1000}, "EnviormentalSensor_S0", 50);
    SensorViz("scene", {x: 0, y: 0, z: 1000}, "EnviormentalSensor_S1", 50);

    CameraStartup("video-select", "video", function(err) {alert(err);});

    var dev = new Device("camera-mode", "map-mode", function() { StartCapture(); }, function() { StopCapture(); });
});
```

This attaches the device to display the camera-mode element when in portrait, and map-mode element when in landscape, and also calls the appropriate functions (arguments 3 and 4) respectively. So the function which calls <b>StartCapture</b> will be called when the phone detect it's in portrait mode, and <b>StopCapture</b> when it's not. 

Then, we might want to make sure that our 3D scene is connected with the device orientation somehow, easy! We jsut do this:

```js
window.addEventListener("load", function()
{
    SensorViz("scene", {x: 1000, y: 0, z: 0}, "EnviormentalSensor_Sokigo1", 50);
    SensorViz("scene", {x: -1000, y: 0, z: 0}, "Sokigo_spatial", 50);
    SensorViz("scene", {x: 0, y: 0, z: -1000}, "EnviormentalSensor_S0", 50);
    SensorViz("scene", {x: 0, y: 0, z: 1000}, "EnviormentalSensor_S1", 50);

    CameraStartup("video-select", "video", function(err) {alert(err);});

    var dev = new Device("camera-mode", "map-mode", function() { StartCapture(); }, function() { StopCapture(); });

    dev.BindToCamera("cameraTransform");
    dev.TrackLocation(function(position) { alert(position); }
});
```

This binds the device to the XML3D element we created earlier, called "cameraTransform", and enables the location tracking service which, when a new position is available, simply prints it out on the screen. While this is all good for when we are moving around outside, it doesn't provide us with any good tracking when inside. To address this, there is a QR feature implemented into this library.

## QR
To add a QR reader, we simply create a new QR object:

```js
window.addEventListener("load", function()
{
    SensorViz("scene", {x: 1000, y: 0, z: 0}, "EnviormentalSensor_Sokigo1", 50);
    SensorViz("scene", {x: -1000, y: 0, z: 0}, "Sokigo_spatial", 50);
    SensorViz("scene", {x: 0, y: 0, z: -1000}, "EnviormentalSensor_S0", 50);
    SensorViz("scene", {x: 0, y: 0, z: 1000}, "EnviormentalSensor_S1", 50);

    CameraStartup("video-select", "video", function(err) {alert(err);});

    var dev = new Device("camera-mode", "map-mode", function() { StartCapture(); }, function() { StopCapture(); });

    dev.BindToCamera("cameraTransform");
    dev.TrackLocation(function(position) { alert(position); }

    var qr = new QR("video")
    qr.AddListener("p", function(pos) { alert(pos); }
    InitiateCapture(function(data) { qr.Update(data); }, 1000);
});
```

This will attach the QR parser to the \<video\> tag we created earlier (also called "video"...) and create a new listener. A listener works like this - The QR code is parsed, if the first characters before the first semicolon (;) match a listener, that listener callback will be called. In our example we assume all positional QR codes begin with "p;" followed by any number of data.

Because QR parsing can get quite computationally expensive, we amortize the cost by only running the QR scanner once every second. The <b>InitiateCapture</b> (from [[Camera]]) function tells the camera to start capturing the image frame-by-frame. Each time it gets a new image, it sends the pixels to the QR reader with the interval of 1000 milliseconds (1 second). 

## Adding new visualizations
As previously mentioned, the [[SensorViz]] is very simple, and it hard codes many things. Providing your own sensor visualization technique is very useful, so look at [[SensorViz]] for inspiration on how to make your own visualizations.

## End
I hope this tutorial was helpful for you! Be sure to visit [[Home]] for documentation regarding each unique module. Have fun!
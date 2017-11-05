ANT API is the programming interface for machine learning applications running on IoT devices.

There are 5 basic variable types in JavaScript as following. In this document, we use those basic variable types as the type of return values or parameters.

| **General Type** | **Javscript Type** |
|-------------|-------------|
| INT | Integer |
| FLOAT | Number | 
| STRING | String |
| OBJECT | Object |
| FUNCTION | Function |



## App API
App API is the set of APIs for managing application's life-cycle states.

You need to load app API module before you use its API as following.

```
var appApi = require(process.env.ANT_BIN_DIR + 'ant').app();
```

### onTermination()

> _void_ **onTermination**(_Function_ onTerminationCallback())

```onTermination()``` registers given ```onTerminationCallback```, which will be called when application termination event comes.

```onTerminationCallback``` contains jobs that should be done before the application is terminated.

#### Example

```
var appApi = require('app-api');
appApi.onTermination(function () {
  console.log("This function is called before this app is terminated.");
});
```

## Sensor API
Sensor API is the set of APIs for acquiring the sensor data on the device.

You need to load sensor API module before you use its API as following.

```
var sensorApi = require(process.env.ANT_BIN_DIR + '/api/sensor-api');
```

### GetSensorlist()
> _Object_ **GetSensorlist**();

```GetSensorlist()``` returns the object containing the number of sensors, and those names.

You can get the number of sensors with the member, 'sensorNum', and the names of sensors with 'sensorList'.

The example shows how to print all the sensor names. You can use those to get the sensor value with variable.

#### Example

```
var sensorApi = require(process.env.ANT_BIN_DIR + '/api/sensor-api');
var sensorList = sensorApi.GetSensorlist();

// Get # of sensors
console.log('sensor num: ' + sensorList.sensorNum);

// Print sensor list
var sensorNum = sensorList.sensorNum;
var i = 0;
for(i=0; i<sensorNum; i++){
  var sensorIndex = 'sensor' + (i+1);
  console.log('sensor' + (i+1) + ': ' +  sensorList[sensorIndex]);
}
```

### Get()

> _Object_ **Get**(_String_ sensor_name);

```Get()``` acquires the value of the target sensor, of which name(```sensor_name```) is given as a parameter.

And it returns the object of sensor values, which contains the sensor values as a member.

(This is because, some sensor has several sensor values such as accelerometer)


#### Example

```
var sensorApi = require(process.env.ANT_BIN_DIR + '/api/sensor-api');
var value = sensorApi.Get("TOUCH").TOUCH;
```

### On()

> _Integer_ **On**(_String_ sensor_name, _String_ method_type, _Integer_ interval, _Function_ callback(_Object_ sensor_object));

```On()``` is an advanced ```Get()``` with additional features: Periodic way, and Event-driven way

The ```method_type``` can be ```Periodic```(periodic way) or ```Notify```(event-driven way).

Literally, Periodic ```On()``` gets the sensor value of target sensor every ```interval``` period.

Event-driven ```On()``` gets the sensor value when the value changes.

The period is minimum interval detecting the change.


#### Example
```
var sensorApi = require(process.env.ANT_BIN_DIR + '/api/sensor-api');
sensorApi.On("TOUCH", "PERIODIC", 5000, function(touch) {
  console.log("Callback came!");
  console.log("Touch value is " + touch.TOUCH);
});
sensorApi.On("TOUCH", "NOTIFY", 5000, function(touch) {
  console.log("Touch value changed");
  console.log("Touch value is " + touch.TOUCH);
});
```


## Camera API

Camera API is the set of APIs for using and managing the camera on the device.

You need to load camera API module before you use its API as following.

```
var cameraApi = require(process.env.ANT_BIN_DIR + '/api/camera-api');
var camObj = new cameraApi.ANTRecording();
```

### recordingStart()

> _void_ **recordingStart**(_Integer_ camera_num, _String_ file_path, _Integer_ seconds, _Function_ callback);

```recordingStart()``` starts recording of the camera specified by ```camera_num```.

It records for the ```seconds``` and stores recorded data in the ```file_path```.

After the recording is finished, the ```callback``` function is called.

#### Example

```
var cameraApi = require(process.env.ANT_BIN_DIR + '/api/camera-api');
var camObj = new cameraApi.ANTRecording();
camObj.recordingStart(0, process.env.ANT_DATA_DIR + "test.mp4”, 10, function() {
  console.log(“Recording is finished”);
});
```

### recordingStop()

> _void_ **recordingStop**(_Integer_ camera_num);

```recordingStop()``` stops all recording of the camera specified by ```camera_num```.

### snapshot()

> _void_ **snapshot**(_Integer_ camera_num, _String_ file_path);

```snapshot()``` takes a snapshot of the current camera view specified by ```camera_num```.

It stores this snapshot in the ```file_path```. 

### streamingStart()

> _void_ **streamingStart**(_Integer_ camera_num, _String_ ip_addr, _Integer_ port);

```streamingStart()``` starts streaming of the camera specified by ```camera_num```.

It creates a tcp server with the ```ip_addr``` and ```port``` passed as parameters.

#### Example

```
var cameraApi = require(process.env.ANT_BIN_DIR + '/api/camera-api');
var camObj = new cameraApi.ANTRecording();
camObj.streamingStart(0, “192.168.49.1”, 5000);
```

### streamingStop()

> _void_ **streamingStop**(_Integer_ camera_num);

```streamingStop()``` stops streaming of the camera specified by ```camera_num```.

### sensorOverlayStart()

> _void_ **sensorOverlayStart**(_Integer_ camera_num, _String_ sensor_name);

```sensorOverlayStart()``` starts the sensor(```sensor_name```) overlay on the camera video specified by ```camera_num```.

#### Example

```
var cameraApi = require(process.env.ANT_BIN_DIR + '/api/camera-api');
var camObj = new cameraApi.ANTRecording();
camObj.sensorOverlayStart(0, “BUTTON”);
```

### sensorOverlayStop()

> _void_ **sensorOverlayStop**(_Integer_ camera_num, _String_ sensor_name);

```sensorOverlayStop()``` stops the sensor(```sensor_name```) overlay on the camera video specified by ```camera_num```.

### delayStreamingStart()

> _void_ **delayStreamingStart**(_Integer_ camera_num, _Integer_ delay_seconds);

```delayStreamingStart()``` starts delayed streaming of the camera specified by ```camera_num``` for event recording.

It is similar to ```streamingStart()```, but does not require ```ip_addr``` and ```port```.

Because it is set automatically by the camera manager.

Instead, you should set the ```delay_seconds``` to how long the video will be delayed.

If ```delay``` is 0, ```eventRecStart()``` performs the same operation as ```recordingStart()```.

It must be called before using ```eventRecStart()```.

### delayStreamingStop()

> _void_ **delayStreamingStop**(_Integer_ camera_num);

```delayStreamingStop()``` stops delayed streaming of the camera specified by ```camera_num```.

It is similar to ```streamingStop()```.

### eventRecStart()

> _void_ **eventRecStart**(_Integer_ camera_num, _String_ file_path, _Integer_ seconds);

```eventRecStart()``` starts event recording of the camera specified by ```camera_num```.

To use it, ```delayStreamingStart()``` must be called first.

Unlike ```recordingStart()```,  it records from ```- delay_seconds``` to ```seconds - delay_seconds``` based on the current time.

It stores recorded data in ```file_path```.

#### Example

```
var cameraApi = require(process.env.ANT_BIN_DIR + '/api/camera-api');
var camObj = new cameraApi.ANTRecording();
camObj.delayStreamingStart(0, 10);
setTimeout(function() {
  console.log(“Event generation (after 15 seconds)”);
  camObj.eventRecStart(0, process.env.ANT_DATA_DIR + "event_test.mp4”, 20);
  console.log(“Stores recorded video from -10sec to 10sec”);
}, 15000);
```

### eventRecStop()

> _void_ **eventRecStop**(_Integer_ camera_num);

```eventRecStop()``` stops event recording of the camera specified by ```camera_num```.
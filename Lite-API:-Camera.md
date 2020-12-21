*Parent Document: [[ANT APIs]]*

With **ANT Camera API**, applications can use cameras or sensors without knowing the details of camerahardware.

You need to load camera API module before you use its API as following.

```
var cameraAPI = require('ant').camera;
```

# Basic Camera Element
## CameraAPI.createCameraElement()

# Device-specific Camera Element
## CameraAPI.createRPiCameraElement()

## CameraAPI.createV4L2CameraElement()

## CameraAPI.createNvidiaCameraElement()

## CameraAPI.createTestCameraElement()

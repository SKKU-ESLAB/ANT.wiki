*Parent Document: [[ANT APIs]]*

**Cloud API** is the set of APIs for reporting the output of IoT applications to the cloud server.

You need to load cloud API module before you use its API as following.

```javascript
var cameraApi = require(process.env.ANT_BIN_DIR + '/api/cloud');
```
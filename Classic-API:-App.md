*Parent Document: [[ANT APIs]]*

**App API** is the set of APIs for managing application's life-cycle states.

You need to load app API module before you use its API as following.

```javascript
var appApi = require(process.env.ANT_BIN_DIR + 'ant').app();
```

## onLaunch()

## onTermination()

> _void_ **onTermination**(_Function_ onTerminationCallback())

```onTermination()``` registers given ```onTerminationCallback```, which will be called when application termination event comes.

```onTerminationCallback``` contains jobs that should be done before the application is terminated.

### Example

```javascript
var appApi = require('app-api');
appApi.onTermination(function () {
  console.log("This function is called before this app is terminated.");
});
```

## appReady()
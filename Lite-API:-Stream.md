*Parent Document: [[ANT APIs]]*

With **ANT Stream API**, applications can build their own sensor data stream pipeline.

Stream API comprises of pipeline functions and element functions.

You need to load stream API module before you use its API as following.

```
var streamAPI = require('ant').stream;
```

# Pipeline
## StreamAPI.createPipeline()

## Pipeline.binAdd()

## Pipeline.setState()

## Pipeline.linkMany()

## Pipeline.unref()

# Element
## StreamAPI.createElement()

## Element.setProperty()

## Element.setCapsProperty()

## Element.connectSignal()

## Element.link()

# Common
## StreamAPI.initialize()
## StreamAPI.finalize()
## StreamAPI.isInitialized()
## StreamAPI.callDbusMethod()
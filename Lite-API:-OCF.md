*Parent Document: [[ANT APIs]]*

**OCF API** takes charge of supporting OCF (Open Connectivity Foundation) standard-based communication.

The OCF API is composed of OCF-server functions and OCF-client functions.

You need to load OCF API module before you use its API as following.

```
var ocfAPI = require('ocf');
```

# OCF Common
## OCFAdapter OCF.getAdapter()

## void OCFAdapter.initialize()

## void OCFAdapter.deinitialize()

## void OCFAdapter.setPlatform()

## void OCFAdapter.getPlatform()

## void OCFAdapter.addDevice()

## void OCFAdapter.getDevices()

## void OCFAdapter.getDevice()

## void OCFAdapter.onPrepareEventLoop()

## void OCFAdapter.start()

## void OCFAdapter.stop()

# OCF Representation

## void OCFAdapter.repStartRootObject()

## void OCFAdapter.repSet()

## void OCFAdapter.repEndRootObject()

# OCF Server
## void OCFAdapter.onPrepareServer()

## OCFResource OCF.createResource()

## void OCFAdapter.addResource()

## void OCFAdapter.deleteResource()

## void OCFAdapter.getResources()

## void OCFAdapter.sendResponse()

# OCF Client
## void OCFAdapter.onPrepareClient()

## void OCFAdapter.discovery()

## void OCFAdapter.stopDiscovery()

## void OCFAdapter.isDiscovering()

## void OCFAdapter.observe()

## void OCFAdapter.stopObserve()

## void OCFAdapter.get()

## void OCFAdapter.delete()

## void OCFAdapter.initPost()

## void OCFAdapter.post()

## void OCFAdapter.initPut()

## void OCFAdapter.put()
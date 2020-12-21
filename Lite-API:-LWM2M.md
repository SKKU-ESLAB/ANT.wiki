*Parent Document: [[ANT APIs]]*

**LWM2M API** takes charge of supporting communications based on LWM2M (LightWeight Machine-To-Machine).

The LWM2M API is composed of LWM2M-client functions and LWM2M-bootstrap-server functions.

Since LWM2M-server is usually used in user devices or server-level devices, ANT framework does not support LWM2M server APIs.

You need to load LWM2M API module before you use its API as following.

```
var lwm2mAPI = require('lwm2m');
```

# LWM2M Client
## LWM2MAPI.createClient()

## LWM2M.createSmartObject()

## LWM2MClient.register()

## LWM2MClient.on()

## SmartObject.init()

# LWM2M Bootstrap Server
## LWM2MAPI.createBootstrapServer()

## LWM2MBoostreapServer.on()

## LWM2MBoostreapServer.configure()

## LWM2MBoostreapServer.start()
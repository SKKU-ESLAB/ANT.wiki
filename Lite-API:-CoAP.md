*Parent Document: [[ANT APIs]]*

**CoAP API** takes charge of supporting communications based on CoAP (Constrained Application Protocol).

The CoAP API is composed of CoAP-server functions, CoAP-client functions, and CoAP-common functions.

You need to load CoAP API module before you use its API as following.

```
var coapAPI = require('coap');
```

# CoAP Server
## CoAP.createServer()

## CoAPServer.onEvent()

## CoAPServer.listen()

## CoAPResponse.end()

## CoAPResponse.get()

# CoAP Client
## CoAP.request()

## CoAPRequest.onEvent()

## CoAPRequest.end()
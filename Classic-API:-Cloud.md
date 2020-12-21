*Parent Document: [[ANT APIs]]*

**Cloud API** is the set of APIs for reporting the output of IoT applications to the cloud server.

You need to load cloud API module before you use its API as following.

```javascript
var cloudApi = require(process.env.ANT_BIN_DIR + '/api/cloud');
```

# MQTT
## CloudAPI.connectMQTT()
* MQTTConnection CloudAPI.connectMQTT(String bridgeHostname, Integer bridgePort, String clientId, String username, String protocol, String secureProtocol, Function callback)

## MQTTConnection.connect()
* MQTTConnection.connect(Object connectionArgs, Function callback)

## MQTTConnection.subscribe()

## MQTTConnection.unsubscribe()

## MQTTConnection.publish()

## MQTTConnection.close()
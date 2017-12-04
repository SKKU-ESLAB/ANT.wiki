*Parent Document: [[API]]*

**Communication API** is the set of APIs for sending or receiving message via network communication.

For now, the messages are transmitted via **adaptive connection** switching Bluetooth and Wi-fi Direct.

```
var commApi = require(process.env.ANT_BIN_DIR + 'ant').comm();
```

## sendToCompanion()

> _void_ **sendToCompanion**(_String_ receiverName, _String_ data)

```sendToCompanion()``` sends a string-formatted ```data``` to the target receiver process on companion device, of which name is ```receiverName```.
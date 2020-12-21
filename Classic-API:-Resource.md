*Parent Document: [[ANT APIs]]*

**Resource API** is the set of APIs for communicating between ANT framework's sub-modules via IPC or RPC.

You need to load resource API module before you use its API as following.

```
var resourceApi = require(process.env.ANT_BIN_DIR + 'resource').app();
```
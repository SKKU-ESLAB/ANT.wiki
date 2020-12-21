*Parent Document: [[ANT APIs]]*

**Resource API** comprises of resource-server functions and resource-client functions.

Submodules in ANT framework communicates each other by the Resource API.

Resource API routes the resource request/response messages to the destination resource, and then internally calls IPC or RPC functions.

You need to load resource API module before you use its API as following.

```
var resourceApi = require('ant').resource;
```

# Resource Client

# Resource Server
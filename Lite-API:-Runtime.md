*Parent Document: [[ANT APIs]]*

**Runtime API** comprises of the app-lifecycle functions and miscellaneous utility functions.

You need to load runtime API module before you use its API as following.

```
var runtimeApi = require(process.env.ANT_BIN_DIR + 'runtime').app();
```

# App Lifecycle

# Misc. Utility
*Parent Document: [[ANT APIs]]*

**Runtime API** comprises of the app-lifecycle functions and miscellaneous utility functions.

You need to load runtime API module before you use its API as following.

```javascript
var runtimeAPI = require('ant').runtime;
```

# App Lifecycle

## setCurrentApp()
> _String_ **setCurrentApp**(Function on_initialize, Function on_start, Function on_stop);

```setCurrentApp()``` registers functions in charge of application lifecycle in App Runtime.

And it returns whether it succeeded in registering the app runtime.

- ```on_initialize```: Called when installing an application.
- ```on_start```: Called at application startup.
- ```on_stop```: Called when the application program is stopped.

It returns a ```result```(_String_) of “Success” if it succeeds in registering in App Runtime and “Failed” if it fails.

### Example

```javascript
var onInitialize = function () {
  console.log("onInitialize");
);
var onStart = function () {
  console.log('onStart');
);
var onStop = function () {
  console.log('onStop');
};

runtimeAPI.setCurrentApp(onInitialize, onStart, onStop);
```

## getCurrentApp()
> _Object_ **getCurrentApp**();

```getCurrentApp()``` returns the app currently registered in the App Runtime.

If there is no registered app, ```undefined``` is returned.

### Example

```javascript
var app = runtimeAPI.getCurrentApp();
if (app != undefined) {
  app.start();
  app.stop();
```


# Misc. Utility

## getPssInKB()
> _Number_ **getPssInKB**();

```getPssInKB()``` returns the PSS of the currently running app.

### Example

```javascript
var pss = runtimeAPI.getPssInKB();
```

## getEnv()
> _String_ **getEnv**(String envKey);

```getEnv()``` returns the value of the environment variable according to ```envKey```.

- ```envKey```: Key value of environment variable

### Example

```javascript
var antRootDir = runtimeAPI.getEnv('ANT_ROOT);
```

## downloadFileViaHTTP()
> _Boolean_ **downloadFileViaHTTP**(String url, String downloadPath);

```downloadFileViaHTTP()``` downloads a file.

- ```url```: URL to download
- ```downloadPath```: Directory to save downloaded files

It returns whether the download was successful.

### Example

```javascript
var resultDownload = runtimeAPI.downloadFileViaHTTP(modelUrl, modelArchivePath);
```

## unarchive()
> _Boolean_ **unarchive**(String archiveFilePath, String targetDirPath);

```unarchive()``` decompresses the file.

- ```archiveFilePath```: Path to compressed file
- ```targetDirPath```: Directory path to decompress

It returns whether the decompression was successful.

### Example

```javascript
var resultArchive = runtimeAPI.unarchive(modelArchivePath, modelDirectoryPath);
```

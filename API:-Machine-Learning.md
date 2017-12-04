*Parent Document: [[API]]*

Machine Learning API is the set of APIs for running inference with leveraging machine learning algorithms such as ANN(artificial neural networks), DNN(deep neural networks).

# MLAPI Object

You need to load machine learning API(MLAPI) object before you use its API as following. With MLAPI, you can retrieve ```MLAPIInferenceUnit``` object from this ```MLAPI``` object.

```
var mlApi = require(process.env.ANT_BIN_DIR + 'ant').ml();
```

## loadAsync()

> _void_ **loadAsync**(_String_ modelPackagePath, _Object<MLAPIDataUnit>_ params, _Function_ callback)

> **callback**: _void_ (_Object<MLAPIInferenceUnit>_ iu)

It makes machine learning daemon read machine learning model descriptor which is located at `modelPackagePath`, and creates an `InferenceUnit` object. The loaded `InferenceUnit` object will be registered to inference unit directory. After loading, callback will be called with the inference unit as argument `iu`.

* **Argument 0**: _String_ modelPackagePath

  Absolute path of machine learning model’s descriptor file

* **Argument 1**: _Object<MLAPIDataUnit>_ params

  Parameter of inference unit. It can accept only parameters that is defined in model descriptor.

* **Argument 2**: _Function_ callback
  * Callback Argument 0: _Object<MLAPIInferenceUnit>_ iu
* **Return**: _void_

## getInferenceUnitsAsync()

> _void_ **getInferenceUnitsAsync**(_Function_ callback)

> **callback**: _void_ (_Array<Object<MLAPIInferenceUnit>>_ ius)

It retrieves the list of inference units that are registered to inference unit directory of MLDaemon. After retrieving inference unit list, callback will be called with the list as argument `ius`.

* Argument 0: Function callback
  * Callback Argument 0: Array<Object<InferenceUnit>> ius
* Return: void

# MLAPIInferenceUnit Object
```MLAPIInferenceUnit``` object represents ```InferenceUnit``` running on the machine learning framework, the basic unit of machine learning inference.

## setInputAsync()
> _void_ **setInputAsync**(_String_ sourceUri, _String_ inputName, _Function_ callback)

> **callback**: _void_ (_void_)

It sets a connection of an input source(of which URI is `sourceUri`) and a input of inference unit(of which name is `inputName`).

* **Argument 0**: _String_ inputName

  The name of inference unit’s input

* **Argument 1**: _String_ sourceUri

  The URI of input source. If `sourceUri` is null or empty string, reset the connection.

* **Argument 2**: _Function_ callback

  Callback function called when setting input is done.

* Return: void

## setOnOutputAsync()

## startAsync()

## stopAsync()

## unloadAsync()

## getResourceUsageAsync()

## name

## type
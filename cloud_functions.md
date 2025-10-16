<a id="top"></a>

# **Cloud Functions Overview**

![](assets/Cloud%20FunctionsBanner.png)

Cloud Functions for Firebase is a server-less framework that lets you automatically run backend code in response to events triggered by Firebase features and HTTPS requests. Your JavaScript or TypeScript code is stored in Google's cloud and runs in a managed environment, meaning there is no need to manage and scale your own servers.
Check the [official page](https://firebase.google.com/docs/functions) for more information.

## Setup

Before starting to use any Firebase extensions, you are required to follow some initial configuration steps. However unlike most of the modules this is purely server-side, as you will be creating JavaScript functions that you can later call using the [http_request](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asynchronous_Functions/HTTP/http_request.htm) function from inside your GameMaker project.

* [Create Project](guides_analytics#create-project)
* [Firebase Console](guides_cloud_storage#firebase-console)
* [Platform Setup](guides_cloud_storage#platform-setup)

## Functions

These are the functions in this module:

* [FirebaseCloudFunctions_Call](cloud_functions#firebasecloudfunctions_call)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCloudFunctions_Call

This function calls the cloud function with the given name and the given parameters.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseCloudFunctions_Call(function, params, timeout=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|function|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the function to call|
|params|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm) or [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|The parameters to pass to the function|
|timeout|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An optional timeout value in seconds. Defaults to 0.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

Triggered on a successful function call:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseCloudFunctions_Call"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The async request ID|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The status code of the call|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The data returned by the function call|

<br>

Triggered when an error occurred:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseCloudFunctions_Call"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The async request ID|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The status code of the call|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A message describing the error that occurred|

<br>

**Example:**

```gml
async_id = FirebaseCloudFunctions_Call("my_cloud_function", {text: "Hello!", number: 100});
```

```gml
/// Async Social Event
if (async_load[? "listener"] != async_id) { exit; }

if (!ds_map_exists(async_load, "value")) { exit; }

show_debug_message($"Result: {async_load[? "value"]}");
```

<br>

<br>
<a id="top"></a>

# **Remote Config**

![](assets/remoteconfigBanner.png)

Firebase Remote Config is a cloud service that lets you change the behavior and appearance of your app without requiring users to download an app update. When using Remote Config, you create in-app default values that control the behavior and appearance of your app. Then, you can later use the Firebase console or the Remote Config backend APIs to override in-app default values for all app users or for segments of your user base. Your app controls when updates are applied, and it can frequently check for updates and apply them with a negligible impact on performance.
Check the [official page](https://firebase.google.com/docs/remote-config) for more information.

## Setup

Before you can start using any Firebase module extensions you are required to follow some initial configuration. However if you've already done these for any of the other modules you can skip this configuration section and go straight to using the API functions.

* [Create Project](guides_analytics#Create_Project)
* [Platform Setup](guides_cloud_messaging#Platform_Setup) (**Remote Config** enabling steps are required)

## Functions

The following functions are given for working with the Firebase Remote Config extension:

* [FirebaseRemoteConfig_FetchAndActivate](remote_config#firebaseremoteconfig_fetchandactivate)
* [FirebaseRemoteConfig_GetDouble](remote_config#firebaseremoteconfig_getdouble)
* [FirebaseRemoteConfig_GetKeys](remote_config#firebaseremoteconfig_getkeys)
* [FirebaseRemoteConfig_GetString](remote_config#firebaseremoteconfig_getstring)
* [FirebaseRemoteConfig_Initialize](remote_config#firebaseremoteconfig_initialize)
* [FirebaseRemoteConfig_Reset](remote_config#firebaseremoteconfig_reset)
* [FirebaseRemoteConfig_SetDefaultsAsync](remote_config#firebaseremoteconfig_setdefaultsasync)
* [FirebaseRemoteConfig_AddOnConfigUpdateListener](remote_config#firebaseremoteconfig_addonconfigupdatelistener)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseRemoteConfig_FetchAndActivate

This function asynchronously fetches and then activates the fetched configs. If the time elapsed since the last fetch from the Firebase Remote Config backend is more than the set minimum fetch interval, configs are fetched from the backend. After the fetch is complete, the configs are activated so that the fetched key-value pairs take effect.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseRemoteConfig_FetchAndActivate()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseRemoteConfig_FetchAndActivate"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function task succeeded.|

<br>

**Example:**

```gml
FirebaseRemoteConfig_FetchAndActivate();
```
In the code above we are fetching and activating the Remote Config data from the Firebase servers. The function callback can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "FirebaseRemoteConfig_FetchAndActivate")
{
    if (async_load[? "success"])
    {
        var _keysJSON = FirebaseRemoteConfig_GetKeys();
        var _keys = json_parse(_keysJSON);
        var _count = array_length(_keys);
        show_debug_message("Remote Config Data:");

        for(var i = 0 ; i < _count; i++)
        {
            var _key = _keys[i];
            show_debug_message("key: " + FirebaseRemoteConfig_GetString(_key));
        }
    }
}
```
The code above matches the response against the correct event **type**, and if the function task succeeded it gets all keys (using the function [FirebaseRemoteConfig_GetKeys](remote_config#firebaseremoteconfig_getkeys)) that are afterwards parsed into an array (using the [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) function). Finally it gets all their values as strings (using [FirebaseRemoteConfig_GetString](remote_config#firebaseremoteconfig_getstring) and logs them to the console.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseRemoteConfig_GetDouble

This function returns the parameter value for the given key as a real. It evaluates the value of the parameter in the following order:

1. The activated value, if the last successful [FirebaseRemoteConfig_FetchAndActivate](remote_config#firebaseremoteconfig_fetchandactivate) contained the key.
2. The default value, if the key was set with [FirebaseRemoteConfig_SetDefaultsAsync](remote_config#firebaseremoteconfig_setdefaultsasync).
3. The default real value: `0` (zero).

<br>

**Syntax:**

> ```gml
> FirebaseRemoteConfig_GetDouble(key)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key of the remote config parameter to get the value from.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
var _magicNumber = FirebaseRemoteConfig_GetDouble("MagicNumber");
```
The code above reads the **double** value parameter for the key `"MagicNumber"` that is stored in the Remote Config Extension map.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseRemoteConfig_GetKeys

Returns a JSON formatted string of all the available keys.

<br>

**Syntax:**

> ```gml
> FirebaseRemoteConfig_GetKeys()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _keysJSON = FirebaseRemoteConfig_GetKeys();
var _keys = json_parse(_keysJSON);
var _count = array_length(_keys);
show_debug_message("Remote Config Data:");

for(var i = 0 ; i < _count; i++)
{
     var _key = _keys[i];
     show_debug_message("key: " + FirebaseRemoteConfig_GetString(_key)));
}
```
The code above gets all keys (using the function [FirebaseRemoteConfig_GetKeys](remote_config#firebaseremoteconfig_getkeys)) that are afterwards parsed into an array (using the [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) function). Finally it gets all their values as strings (using [FirebaseRemoteConfig_GetString](remote_config#firebaseremoteconfig_getstring) and logs them to the console.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseRemoteConfig_GetString

This function returns the parameter value for the given key as a string. It evaluates the value of the parameter in the following order:

1. The activated value, if the last successful [FirebaseRemoteConfig_FetchAndActivate](remote_config#firebaseremoteconfig_fetchandactivate) contained the key.
2. The default value, if the key was set with [FirebaseRemoteConfig_SetDefaultsAsync](remote_config#firebaseremoteconfig_setdefaultsasync).
3. The default string value: `""` (empty string).

<br>

**Syntax:**

> ```gml
> FirebaseRemoteConfig_GetString(key)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key of the remote config parameter to get the value from.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _configuration = FirebaseRemoteConfig_GetString("Configuration");
```
The code above reads the **string** value parameter for the key `"Configuration"` that is stored in the Remote Config Extension map.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseRemoteConfig_Initialize

This function initializes the Firebase Remote Config extension and sets the minimum interval between successive fetch calls. Any fetches performed within the interval of the last fetch will use values returned during that fetch.

> [!NOTE]
>
>  The default fetch interval is 3600 seconds.

<br>

**Syntax:**

> ```gml
> FirebaseRemoteConfig_Initialize(fetchInterval)
> ```

|Argument|Type|Description|
|----|----|----|
|fetchInterval|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The minimum fetch Interval duration in seconds.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebaseRemoteConfig_Initialize(1000);
```
  The code above initializes the Firebase Remote Config extension and sets the fetch interval to `1000` seconds.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseRemoteConfig_Reset

This function deletes all activated, fetched and defaults configs and resets all Firebase Remote Config settings.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseRemoteConfig_Reset()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseRemoteConfig_Reset"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function task succeeded.|

<br>

**Example:**

```gml
FirebaseRemoteConfig_Reset();
```
In the code above we request for the reset of the Remote Config value. The function callback can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseRemoteConfig_Reset")
{
    if (async_load[? "success"])
    {
        show_debug_message("FirebaseRemoteConfig_Reset() SUCCEEDED");
    }
    else
    {
        show_debug_message("FirebaseRemoteConfig_Reset() FAILED");
    }
}
```
The code above matches the response against the correct event **type**, and logs the success of the operation.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseRemoteConfig_SetDefaultsAsync

This function asynchronously sets the default configs using the given JSON formatted string with a set of key-value pairs. Contained values can only be strings or reals.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseRemoteConfig_SetDefaultsAsync(jsonString)
> ```

|Argument|Type|Description|
|----|----|----|
|jsonString|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The JSON formatted representation of a struct with default key/value pairs.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseRemoteConfig_SetDefaultsAsync"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function task succeeded.|

<br>

**Example:**

```gml
var _jsonData = { name: "John", age: 10 };
FirebaseRemoteConfig_SetDefaultsAsync(json_stringify(_jsonData));

```
In the code above we request to set the default values for the parameters inside the struct (`_jsonData`) the struct is then converted to JSON formatted string (using the built-in function [json_stringify](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_stringify.htm)). The function callback can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseRemoteConfig_SetDefaultsAsync")
{
    if (async_load[? "success"])
    {
        show_debug_message("Default values were set successfully!");
    }
    else
    {
        show_debug_message("Default values failed to be set!");
    }
}
```
The code above matches the response against the correct event **type**, and logs the success of the operation.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseRemoteConfig_AddOnConfigUpdateListener

This function starts listening for real-time config updates from the Remote Config backend and automatically fetches updates from the RC backend when they are available.

> [!NOTE]
>
>  This function is only available on Android and iOS.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseRemoteConfig_AddOnConfigUpdateListener()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseRemoteConfig_AddOnConfigUpdateListener"`|
|keys|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An JSON-encoded array of strings|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether successful|

<br>

**Example:**

```gml
/// Create Event
if(os_type == os_android or os_type == os_ios)
{
    FirebaseRemoteConfig_AddOnConfigUpdateListener();
}
```
In the [Create Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm), the function is called if [os_type](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/OS_And_Compiler/os_type.htm) is either `os_android` or `os_ios`.
```gml
/// Async Social Event
switch(async_load[?"type"])
{
    // @triggered by FirebaseRemoteConfig_FetchAndActivate()
    case "FirebaseRemoteConfig_AddOnConfigUpdateListener":
        if(async_load[?"success"])
        {
            var _arr_strings = json_parse(async_load[?"keys"]);
            array_foreach(_arr_strings, show_debug_message);
        }
        break;

    // Other cases..
}
```
In the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm), the event type is checked. The `"FirebaseRemoteConfig_AddOnConfigUpdateListener"` event type indicates a config update.
If the update is successful, the `"keys"` value is parsed using [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) and the value of each string in the resulting array is output in a debug message (going through all items using [array_foreach](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Variable_Functions/array_foreach.htm)).

<br>

<br>
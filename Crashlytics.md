<a id="top"></a>

# **Crashlytics**

![](assets/crashlyticsBanner.png)

Firebase Crashlytics is a lightweight, real-time crash reporter that helps you track, prioritize, and fix stability issues that erode your app quality. Crashlytics saves you troubleshooting time by intelligently grouping crashes and highlighting the circumstances that lead up to them.
Find out if a particular crash is impacting a lot of users. Get alerts when an issue suddenly increases in severity. Figure out which lines of code are causing crashes. All this information gets delivered to you through the online Firebase Console. Crashlytics also easily integrates into your Android, iOS, macOS, tvOS, and watchOS apps.
Check the [official page](https://firebase.google.com/products/crashlytics) for more information.

## Setup

Before starting to use any Firebase extensions, you are required to follow some general configuration steps; however the Crashlytics extension has some specific requirements which you can read in the pages below:

* [Create Project](guides_analytics#create-project)
* [Crashlytics Setup](guides_crashlytics#crashlytics-setup)
* [Building on iOS](guides_crashlytics#building-on-ios)

## Functions

The following functions are given for working with Firebase Crashlytics extension:

* [FirebaseCrashlytics_Crash](crashlytics#firebasecrashlytics_crash)
* [FirebaseCrashlytics_CrashlyticsCollectionEnabled_Check](crashlytics#firebasecrashlytics_crashlyticscollectionenabled_check)
* [FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set](crashlytics#firebasecrashlytics_crashlyticscollectionenabled_set)
* [FirebaseCrashlytics_DidCrashOnPreviousExecution](crashlytics#firebasecrashlytics_didcrashonpreviousexecution)
* [FirebaseCrashlytics_Log](crashlytics#firebasecrashlytics_log)
* [FirebaseCrashlytics_RecordException](crashlytics#firebasecrashlytics_recordexception)
* [FirebaseCrashlytics_SetCustomKey](crashlytics#firebasecrashlytics_setcustomkey)
* [FirebaseCrashlytics_SetCustomKeys](crashlytics#firebasecrashlytics_setcustomkeys)
* [FirebaseCrashlytics_SetUserIdentifier](crashlytics#firebasecrashlytics_setuseridentifier)
* [FirebaseCrashlytics_UnsentReports_Check](crashlytics#firebasecrashlytics_unsentreports_check)
* [FirebaseCrashlytics_UnsentReports_Delete](crashlytics#firebasecrashlytics_unsentreports_delete)
* [FirebaseCrashlytics_UnsentReports_Send](crashlytics#firebasecrashlytics_unsentreports_send)

## Constants

The following constants are given for working with Firebase Crashlytics extension:

* [FirebaseCrashlyticsResult](crashlytics#firebasecrashlyticsresult)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCrashlytics_Crash

This function throws an error that crashes the app and creates a fatal report to be sent to Crashlytics server. A crash created using this function can be tracked during the next application execution using the method [FirebaseCrashlytics_DidCrashOnPreviousExecution](crashlytics#firebasecrashlytics_didcrashonpreviousexecution).

> [!WARNING]
>
>  This function needs to be called at least once to enable Crashlytics for the first time.

<br>

**Syntax:**

> ```gml
> FirebaseCrashlytics_Crash(errorMessage)
> ```

|Argument|Type|Description|
|----|----|----|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message to report (this will be a **fatal** report).|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebaseCrashlytics_Crash("Test Crash");
```
The code above logs a **fatal error** report to the Crashlytics server. Another way to deal with error reporting would be to call the [exception_unhandled_handler](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Debugging/exception_unhandled_handler.htm) function and override the default error handling function with the example below.

```gml
exception_unhandled_handler(function(_exception) {
    var _info = json_stringify(_exception);

    FirebaseCrashlytics_Crash(_info);
    show_debug_message(_info);
});
```
The code above catches all the exceptions and trigger a **fatal error** report with the information from the exception converted to a string (using the function [json_stringify](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_stringify.htm)) and will also print the same information to the debug console.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCrashlytics_CrashlyticsCollectionEnabled_Check

This function returns whether automatic data collection is enabled or not. The function uses two ways to check whether automatic data collection is enabled, in order of priority:

* If [FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set](crashlytics#firebasecrashlytics_crashlyticscollectionenabled_set) was called, uses its value.
* If the `FirebaseCrashlyticsCollectionEnabled` key is in your app's `Info.plist`, uses that.

<br>

**Syntax:**

> ```gml
> FirebaseCrashlytics_CrashlyticsCollectionEnabled_Check()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (FirebaseCrashlytics_CrashlyticsCollectionEnabled_Check())
{
    FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set(false);
}
```
The code above checks if Crashlytics automatic data collection is enabled and if so it will disable it (using the function [FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set](crashlytics#firebasecrashlytics_crashlyticscollectionenabled_set)).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set

This function is used to enable or disable the automatic data collection configuration for Crashlytics. If this is set, it overrides any automatic data collection settings configured in the extension options as well as any Firebase-wide settings.

If automatic data collection is disabled for Crashlytics, crash reports are stored on the device. To check for unsent reports, use the [FirebaseCrashlytics_UnsentReports_Check](crashlytics#firebasecrashlytics_unsentreports_check) function. Use [FirebaseCrashlytics_UnsentReports_Send](crashlytics#firebasecrashlytics_unsentreports_send) to upload existing reports when automatic data collection is disabled. Use [FirebaseCrashlytics_UnsentReports_Delete](crashlytics#firebasecrashlytics_unsentreports_delete) to delete any reports stored on the device without sending them to Crashlytics.

<br>

**Syntax:**

> ```gml
> FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set(enabled)
> ```

|Argument|Type|Description|
|----|----|----|
|enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to enable automatic data collection.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
if (FirebaseCrashlytics_CrashlyticsCollectionEnabled_Check())
{
    FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set(false);
}
```
The code above checks if automatic data collection is enabled (using [FirebaseCrashlytics_CrashlyticsCollectionEnabled_Check](crashlytics#firebasecrashlytics_crashlyticscollectionenabled_check)) and if so it will disable it.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCrashlytics_Log

This function logs a message that is included in the next fatal or non-fatal report. Logs are visible in the session view on the Firebase Crashlytics console. Newline characters are stripped and extremely long messages are truncated. The maximum log size is 64k. If exceeded, the log rolls such that messages are removed, starting from the oldest.

<br>

**Syntax:**

> ```gml
> FirebaseCrashlytics_Log(message)
> ```

|Argument|Type|Description|
|----|----|----|
|message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The message to be logged.|

<br>

 <br>

<br>

**Returns:**

> [FirebaseCrashlyticsResult](crashlytics#firebasecrashlyticsresult)

<br>

**Example:**

```gml
FirebaseCrashlytics_Log("Entered the " + room_get_name(room) + " room");
```
The code example above will log a message that will be included in the next report; this might be useful for identifying the source of the error within the game (e.g. in the example above we log the name of the current room so we know which room the error originated in).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCrashlytics_RecordException

Records a non-fatal report to send to Crashlytics. Non-fatal reports are manually thrown by the developer and may not represent crashes that occurred during code execution.

<br>

**Syntax:**

> ```gml
> FirebaseCrashlytics_RecordException(errorMessage)
> ```

|Argument|Type|Description|
|----|----|----|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Error message to include in the report.|

<br>

 <br>

<br>

**Returns:**

> [FirebaseCrashlyticsResult](crashlytics#firebasecrashlyticsresult)

<br>

**Example:**

```gml
switch (characterClass)
{
    case "hero":
        // Do something
        break;

    case "enemy":
        // Do something else
        break;

    default:
        // There are no more classes, so we shouldn't be hitting this line
        FirebaseCrashlytics_RecordException("characterClass has an unknown value of :" + characterClass);
        break;
}
```
In the code above we have a switch statement where the variable (`characterClass`) is expected to only be equal to either `"hero"` or `"enemy"`. If it happens to be none of these then we might want to report this even though it's not a fatal error.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCrashlytics_SetCustomKey

This function sets a custom key-value pair that is associated with subsequent fatal and non-fatal reports. Calling this function with an existing key will simply update the value for that key. The value of any key at the time of a fatal or non-fatal event is associated with that event. Keys and associated values are visible in the session view on the Firebase Crashlytics console.

Crashlytics supports a maximum of 64 key/value pairs. New keys beyond that limit are ignored. Keys or values that exceed 1024 characters are truncated.

<br>

**Syntax:**

> ```gml
> FirebaseCrashlytics_SetCustomKey(key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A unique key.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to be associated with the given key.|

<br>

 <br>

<br>

**Returns:**

> [FirebaseCrashlyticsResult](crashlytics#firebasecrashlyticsresult)

<br>

**Example:**

```gml
FirebaseCrashlytics_SetCustomKey("level", room_get_name(room));
```
The code above sets the custom key `"level"` to be included in subsequent reports, which can help the developer know which room caused a certain crash.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCrashlytics_SetCustomKeys

Sets multiple custom key-value pairs for Crashlytics using a JSON-formatted string. Each key-value pair will be associated with subsequent fatal and non-fatal crash reports. If a key already exists, its value will be updated. The values of these keys at the time of a crash or non-fatal event are logged with that event and are visible in the session view on the Firebase Crashlytics console.

Crashlytics supports a maximum of 64 key/value pairs. New keys beyond that limit are ignored. Keys or values that exceed 1024 characters are truncated.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseCrashlytics_SetCustomKeys(key_values)
> ```

|Argument|Type|Description|
|----|----|----|
|key_values|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A json formatted string with key value pairs.|

<br>

 <br>

<br>

**Returns:**

> [FirebaseCrashlyticsResult](crashlytics#firebasecrashlyticsresult)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseCrashlytics_SetCustomKeys"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the operation succeeded.|

<br>

**Example:**

```gml
var _data = { player: global.playerName, level: global.playerLevel };
FirebaseCrashlytics_SetCustomKeys(json_stringify(_data));
```
The example above sets custom keys `"player"` and `"level"` to be included in subsequent crash reports. This can help developers understand the state of the game and identify which player and game level were active when a crash occurred.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCrashlytics_SetUserIdentifier

This function records a user ID (identifier) that is associated with subsequent fatal and non-fatal reports. The user ID is visible in the session view on the Firebase Crashlytics console. Identifiers longer than 1024 characters will be truncated.

<br>

**Syntax:**

> ```gml
> FirebaseCrashlytics_SetUserIdentifier(identifier)
> ```

|Argument|Type|Description|
|----|----|----|
|identifier|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A unique identifier for the current user.|

<br>

 <br>

<br>

**Returns:**

> [FirebaseCrashlyticsResult](crashlytics#firebasecrashlyticsresult)

<br>

**Example:**

```gml
FirebaseCrashlytics_SetUserIdentifier("MyUser1234567");
```
The code above will add additional user information to the any subsequent reports.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCrashlytics_UnsentReports_Check

This function checks the device for any fatal or non-fatal crash reports that haven't yet been sent to Crashlytics. If automatic data collection is enabled, then reports are uploaded automatically and this always returns false in its Async event. If automatic data collection is disabled, this function can be used to check whether the user opted in to send crash reports from their device.

> [!WARNING]
>
>  If there are any unsent reports, this function will only (asynchronously) return `true` for the first time it is called in each game execution.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseCrashlytics_UnsentReports_Check()
> ```

<br>

 <br>

<br>

**Returns:**

> [FirebaseCrashlyticsResult](crashlytics#firebasecrashlyticsresult)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseCrashlytics_UnsentReports_Check"`|
|value|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not there are unsent reports.|

<br>

**Example:**

```gml
FirebaseCrashlytics_UnsentReports_Check();
```
In the code above we are checking for collected unsent reports. The function callback can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseCrashlytics_UnsentReports_Check")
{
    if (async_load[? "value"])
    {
        FirebaseCrashlytics_UnsentReports_Send();
    }
}
```
The code above matches the response against the correct event **type**, and if there are unsent reports we proceed to send them to the Crashlytics servers (using the function [FirebaseCrashlytics_UnsentReports_Send](crashlytics#firebasecrashlytics_unsentreports_send)).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCrashlytics_UnsentReports_Delete

If automatic data collection is disabled, this function queues up any unsent reports on the device for deletion. Otherwise, it does nothing.

<br>

**Syntax:**

> ```gml
> FirebaseCrashlytics_UnsentReports_Delete()
> ```

<br>

 <br>

<br>

**Returns:**

> [FirebaseCrashlyticsResult](crashlytics#firebasecrashlyticsresult)

<br>

**Example:**

```gml
if (async_load[? "type"] == "FirebaseCrashlytics_UnsentReports_Check")
{
    if (async_load[? "value"])
    {
        FirebaseCrashlytics_UnsentReports_Delete();
    }
}
```
The code above exists in the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) as a callback for the [FirebaseCrashlytics_UnsentReports_Check](crashlytics#firebasecrashlytics_unsentreports_check) function, and checks if there are any unsent reports on the device; in that case, it deletes them.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCrashlytics_UnsentReports_Send

If automatic data collection is disabled, this function queues up any unsent reports on the device to be sent to Crashlytics. Otherwise, it does nothing.

<br>

**Syntax:**

> ```gml
> FirebaseCrashlytics_UnsentReports_Send()
> ```

<br>

 <br>

<br>

**Returns:**

> [FirebaseCrashlyticsResult](crashlytics#firebasecrashlyticsresult)

<br>

**Example:**

```gml
if (async_load[? "type"] == "FirebaseCrashlytics_UnsentReports_Check")
{
    if (async_load[? "value"])
    {
        FirebaseCrashlytics_UnsentReports_Send();
    }
}
```
The code above exists in the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) as a callback for the [FirebaseCrashlytics_UnsentReports_Check](crashlytics#firebasecrashlytics_unsentreports_check) function, and checks if there are any unsent reports on the device; in that case, it proceeds to send them to the Crashlytics server.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCrashlytics_DidCrashOnPreviousExecution

This function returns whether the app crashed during its previous run (any errors handled by the [FirebaseCrashlytics_Crash](crashlytics#firebasecrashlytics_crash) function are considered to be crashes by this function).

<br>

**Syntax:**

> ```gml
> FirebaseCrashlytics_DidCrashOnPreviousExecution()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (FirebaseCrashlytics_DidCrashOnPreviousExecution())
{
     FirebaseCrashlytics_UnsentReports_Send();
}
```
The code above checks if the application crashed on its previous execution and in that case, sends all the unsent reports to the Crashlytics servers (using the function [FirebaseCrashlytics_UnsentReports_Send](crashlytics#firebasecrashlytics_unsentreports_send)).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCrashlyticsResult

Represents the possible results for operations in the Crashlytics module.

These constants are referenced by the following functions:

* [FirebaseCrashlytics_Log](crashlytics#firebasecrashlytics_log)
* [FirebaseCrashlytics_RecordException](crashlytics#firebasecrashlytics_recordexception)
* [FirebaseCrashlytics_SetCustomKey](crashlytics#firebasecrashlytics_setcustomkey)
* [FirebaseCrashlytics_SetCustomKeys](crashlytics#firebasecrashlytics_setcustomkeys)
* [FirebaseCrashlytics_SetUserIdentifier](crashlytics#firebasecrashlytics_setuseridentifier)
* [FirebaseCrashlytics_UnsentReports_Check](crashlytics#firebasecrashlytics_unsentreports_check)
* [FirebaseCrashlytics_UnsentReports_Delete](crashlytics#firebasecrashlytics_unsentreports_delete)
* [FirebaseCrashlytics_UnsentReports_Send](crashlytics#firebasecrashlytics_unsentreports_send)

<br>

|Member|Description|
|----|----|
|`FIREBASE_CRASHLYTICS_SUCCESS`|Indicates the operation was completed successfully.|
|`FIREBASE_CRASHLYTICS_ERROR_INVALID_PARAMETERS`|Indicates the operation failed due to invalid input parameters.|

<br>
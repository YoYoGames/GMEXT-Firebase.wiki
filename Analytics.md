<a id="top"></a>

# **Analytics**

## Analytics Overview

![](assets/analyticsBanner.png)

Google Analytics for Firebase provides free, unlimited reporting on up to 500 distinct events. The SDK automatically captures certain key events and user properties, and you can define your own custom events to measure the things that uniquely matter to your business.
Analytics surfaces data about user behavior in your iOS and Android and Web apps, enabling you to make better decisions about your app or game and marketing optimization. View crash data, notification effectiveness, deep-link performance, in-app purchase data, and more.
Check the [official page](https://firebase.google.com/products/analytics) for more information.

## Setup

Before starting to use any Firebase extensions, you are required to follow some initial configuration steps. However if you've already done these for any of the other modules you can skip this configuration section and go straight to using the API functions.

* [Create Project](guides_analytics#Create_Project)
* [Platform Setup](platform_setup)

## Functions

The following functions are given for working with Analytics extension:

* [FirebaseAnalytics_LogEvent](analytics#firebaseanalytics_logevent)
* [FirebaseAnalytics_ResetAnalyticsData](analytics#firebaseanalytics_resetanalyticsdata)
* [FirebaseAnalytics_SetAnalyticsCollectionEnabled](analytics#firebaseanalytics_setanalyticscollectionenabled)
* [FirebaseAnalytics_SetDefaultEventParameters](analytics#firebaseanalytics_setdefaulteventparameters)
* [FirebaseAnalytics_SetSessionTimeoutDuration](analytics#firebaseanalytics_setsessiontimeoutduration)
* [FirebaseAnalytics_SetUserId](analytics#firebaseanalytics_setuserid)
* [FirebaseAnalytics_SetUserProperty](analytics#firebaseanalytics_setuserproperty)

## Constants

The following constants are given for working with Firebase Analytics extension:

* [FirebaseAnalyticsResult](analytics#firebaseanalyticsresult)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAnalytics_LogEvent

This function logs an app event. The event can have up to 25 parameters. Note that events with the same name must have the same parameters. Up to 500 event names are supported. Using predefined [FirebaseAnalytics.Event](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Event) and/or [FirebaseAnalytics.Param](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Param) is recommended for optimal reporting.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAnalytics_LogEvent(event, params)
> ```

|Argument|Type|Description|
|----|----|----|
|event|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The event data (available [events](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Event) reference)|
|params|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The data as a **JSON formatted** string (available [params](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Param) reference)|

<br>

 <br>

<br>

**Returns:**

> [FirebaseAnalyticsResult](analytics#firebaseanalyticsresult)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAnalytics_LogEvent"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the operation succeeded.|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message if the operation fails.|

<br>

**Example:**

```gml
var _data = { screen_name : room_get_name(room) };

FirebaseAnalytics_LogEvent("screen_view", json_stringify(_data));
```
In the code sample above we will submit a log to the event `"screen_view"` (see [event](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Event#SCREEN_VIEW) details), so first create a data struct with a parameter named `"screen_name"` (this is one of the allowed parameters) and convert it to a string using the [json_stringify](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_stringify.htm) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAnalytics_ResetAnalyticsData

This function clears all analytics data for the app from the current device and resets the app instance ID.

> [!NOTE]
>
>  This will not clear analytics previously collected by the app that have already been pushed to the server.

<br>

**Syntax:**

> ```gml
> FirebaseAnalytics_ResetAnalyticsData()
> ```

<br>

 <br>

<br>

**Returns:**

> [FirebaseAnalyticsResult](analytics#firebaseanalyticsresult)

<br>

**Example:**

```gml
if (global.stopDataCollection)
{
    FirebaseAnalytics_ResetAnalyticsData();
    FirebaseAnalytics_SetAnalyticsCollectionEnabled(false);
}
```
The code above will check if a global variable is set to true (`global.stopDataCollection`) and if so we will clear the local collected data for this extension and disable the analytics data collection (using the function [FirebaseAnalytics_SetAnalyticsCollectionEnabled](analytics#firebaseanalytics_setanalyticscollectionenabled)).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAnalytics_SetAnalyticsCollectionEnabled

This function is used to enable or disable analytics collection for the app on the current device. This setting is persisted across app sessions. By default it is enabled.

<br>

**Syntax:**

> ```gml
> FirebaseAnalytics_SetAnalyticsCollectionEnabled(enable)
> ```

|Argument|Type|Description|
|----|----|----|
|enable|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not analytics collection should be enabled.|

<br>

 <br>

<br>

**Returns:**

> [FirebaseAnalyticsResult](analytics#firebaseanalyticsresult)

<br>

**Example:**

```gml
if (global.stopDataCollection)
{
    FirebaseAnalytics_ResetAnalyticsData();
    FirebaseAnalytics_SetAnalyticsCollectionEnabled(false);
}
```
The code above will check if a global variable is set to true and if so we will clear the local collected data (using the function [FirebaseAnalytics_ResetAnalyticsData](analytics#firebaseanalytics_resetanalyticsdata)) for this extension and disable the analytics data collection.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAnalytics_SetDefaultEventParameters

This function sets "default" parameters that will be provided with every event logged from the SDK, including automatic ones. The values passed in the parameters bundle will be added to the map of default event parameters. These parameters persist across app runs. They are of lower precedence than event parameters, so if an event parameter and a parameter set using this function have the same name, the value of the event parameter will be used. The same limitations on event parameters apply to default event parameters.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAnalytics_SetDefaultEventParameters(parameters)
> ```

|Argument|Type|Description|
|----|----|----|
|parameters|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A **JSON formatted** string of a struct to be added to **every** event. These parameters will be added to the default event parameters, replacing any existing parameter with the same name. Valid parameter values are **string** and **double** . Setting a key's value to `pointer_null` will clear that parameter.|

<br>

 <br>

<br>

**Returns:**

> [FirebaseAnalyticsResult](analytics#firebaseanalyticsresult)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAnalytics_SetDefaultEventParameters"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the operation succeeded.|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message if the operation fails.|

<br>

**Example:**

```gml
var _parameters = {
    playerName: "Hero",
    bossName: pointer_null,
};

FirebaseAnalytics_SetDefaultEventParameters(json_stringify(_parameters));
```
With the code above we are setting the default parameters to be used on all further calls to [FirebaseAnalytics_LogEvent](analytics#firebaseanalytics_logevent). First we create a struct (`_parameters`) with a `"playerName"` and `"bossName"` keys, the boss name is set to `pointer_null` meaning it will be removed from the set of default event parameters.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAnalytics_SetSessionTimeoutDuration

This function sets the duration of inactivity (in milliseconds) that terminates the current session. The default value is 1800000 (30 minutes).

<br>

**Syntax:**

> ```gml
> FirebaseAnalytics_SetSessionTimeoutDuration(milliseconds)
> ```

|Argument|Type|Description|
|----|----|----|
|milliseconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Session timeout duration in milliseconds.|

<br>

 <br>

<br>

**Returns:**

> [FirebaseAnalyticsResult](analytics#firebaseanalyticsresult)

<br>

**Example:**

```gml
FirebaseAnalytics_SetSessionTimeoutDuration(3600000); //1 hour
```
The code above sets the timeout duration to 1 hour, meaning that if no events are logged within this timeout the session will be terminated.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAnalytics_SetUserId

This function sets the user ID property. This feature must be used in accordance with [Google's Privacy Policy](https://www.google.com/policies/privacy).

<br>

**Syntax:**

> ```gml
> FirebaseAnalytics_SetUserId(userID)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user ID string  to assign to the user of this app on this device, which must be non-empty and no more than 256 characters long. Setting the ID to `pointer_null` removes the user ID.|

<br>

 <br>

<br>

**Returns:**

> [FirebaseAnalyticsResult](analytics#firebaseanalyticsresult)

<br>

**Example:**

```gml
FirebaseAnalytics_SetUserId("myUser123");
```
The above code will set the user ID to the string `"myUser123"`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAnalytics_SetUserProperty

This function sets a user property to the given value. Up to 25 user property names are supported. Once set, user property values persist throughout the app life cycle and across sessions.

<br>

**Syntax:**

> ```gml
> FirebaseAnalytics_SetUserProperty(key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the user property to set. Should contain 1 to 24 **alphanumeric**  characters or underscores and must start with an **alphabetic** character.<br> <br> > [!WARNING]<br>><br>>  The `"firebase_"`, `"google_"` and `"ga_"` prefixes are reserved and should not be used for user property names.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value of the user property. Values can be up to 36 characters long. Setting the value to `pointer_null` removes the user property.|

<br>

 <br>

<br>

**Returns:**

> [FirebaseAnalyticsResult](analytics#firebaseanalyticsresult)

<br>

**Example:**

```gml
FirebaseAnalytics_SetUserProperty("location", "UK");
```
The code above will set a user property `"location"` to the value `"UK"`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAnalyticsResult

Represents the possible results for operations in the Analytics module.

These constants are referenced by the following functions:

* [FirebaseAnalytics_LogEvent](analytics#firebaseanalytics_logevent)
* [FirebaseAnalytics_ResetAnalyticsData](analytics#firebaseanalytics_resetanalyticsdata)
* [FirebaseAnalytics_SetAnalyticsCollectionEnabled](analytics#firebaseanalytics_setanalyticscollectionenabled)
* [FirebaseAnalytics_SetDefaultEventParameters](analytics#firebaseanalytics_setdefaulteventparameters)
* [FirebaseAnalytics_SetSessionTimeoutDuration](analytics#firebaseanalytics_setsessiontimeoutduration)
* [FirebaseAnalytics_SetUserId](analytics#firebaseanalytics_setuserid)
* [FirebaseAnalytics_SetUserProperty](analytics#firebaseanalytics_setuserproperty)

<br>

|Member|Description|
|----|----|
|`FIREBASE_ANALYTICS_SUCCESS`|Indicates the operation was completed successfully.|
|`FIREBASE_ANALYTICS_ERROR_INVALID_PARAMETERS`|Indicates the operation failed due to invalid input parameters.|

<br>
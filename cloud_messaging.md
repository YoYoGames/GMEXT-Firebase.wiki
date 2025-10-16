<a id="top"></a>

# **Cloud Messaging**

![](assets/cloudMessagingBanner.png)

Using Firebase Cloud Messaging you can notify an app client that a new email or other data is available to be synced. You can send notification messages to drive user re-engagement and retention. For use cases such as instant messaging, a message can transfer a payload of up to 4000 bytes to an app client.
Check the [official page](https://firebase.google.com/docs/cloud-messaging) for more information.

## Setup

Before starting to use any Firebase extensions, you are required to follow some initial configuration steps. However if you've already done these for any of the other modules you can skip this configuration section and go straight to using the API functions.

* [Analytics Guides](guides_analytics)
* [Cloud Messaging Guides](guides_cloud_messaging) (**iOS** requires some additional steps)

## Functions

The following functions are provided for working with the Firebase Cloud Messaging extension:

* [FirebaseCloudMessaging_DeleteToken](cloud_messaging#firebasecloudmessaging_deletetoken)
* [FirebaseCloudMessaging_GetToken](cloud_messaging#firebasecloudmessaging_gettoken)
* [FirebaseCloudMessaging_IsAutoInitEnabled](cloud_messaging#firebasecloudmessaging_isautoinitenabled)
* [FirebaseCloudMessaging_SetAutoInitEnabled](cloud_messaging#firebasecloudmessaging_setautoinitenabled)
* [FirebaseCloudMessaging_SubscribeToTopic](cloud_messaging#firebasecloudmessaging_subscribetotopic)
* [FirebaseCloudMessaging_UnsubscribeFromTopic](cloud_messaging#firebasecloudmessaging_unsubscribefromtopic)
* [FirebaseCloudMessaging_RequestPermission](cloud_messaging#firebasecloudmessaging_requestpermission)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [FIREBASECLOUDMESSAGING_STATE](cloud_messaging#firebasecloudmessaging_state)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCloudMessaging_DeleteToken

This function deletes the FCM registration token for this Firebase project. Note that if auto-init is enabled, a new token will be generated the next time the app is started. Disable auto-init (using the function [FirebaseCloudMessaging_SetAutoInitEnabled](cloud_messaging#firebasecloudmessaging_setautoinitenabled)) to avoid this behaviour.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseCloudMessaging_DeleteToken()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The constant `"FirebaseCloudMessaging_DeleteToken"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function task succeeded.|

<br>

**Example:**

```gml
FirebaseCloudMessaging_DeleteToken()
```
In the code above we request for the FCM token to be deleted. The function callback can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if(async_load[?"type"] == "FirebaseCloudMessaging_DeleteToken")
{
    if(async_load[?"success"])
    {
       show_debug_message("FCM token deleted");
    }
}
```
The code above matches the response against the correct event **type**, and provides a success message if **success** is true.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCloudMessaging_GetToken

Requests the FCM registration token for this Firebase project. This sends information about the application and the device where it's running to the Firebase backend. See [FirebaseCloudMessaging_DeleteToken](cloud_messaging#firebasecloudmessaging_deletetoken) for information on deleting the token.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseCloudMessaging_GetToken()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The constant `"FirebaseCloudMessaging_GetToken"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function task succeeded.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The FCM registration token.|

<br>

**Example:**

```gml
FirebaseCloudMessaging_GetToken();
```
In the code above we request for the current FCM token. The function callback can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if(async_load[?"type"] == "FirebaseCloudMessaging_GetToken")
{
    if(async_load[?"success"])
    {
        global.fcmToken = async_load[? "value"];
    }
}
```
The code above matches the response against the correct event **type**, and if the tasks succeeds it stores the token value into a global variable (`global.fcmToken`).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCloudMessaging_IsAutoInitEnabled

Returns whether FCM auto-initialization is enabled or disabled.

<br>

**Syntax:**

> ```gml
> FirebaseCloudMessaging_IsAutoInitEnabled()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (FirebaseCloudMessaging_IsAutoInitEnabled())
{
    FirebaseCloudMessaging_SetAutoInitEnabled(false);
}
```
The code above checks if auto-initialization is enabled and if it is it disables it (using [FirebaseCloudMessaging_SetAutoInitEnabled](cloud_messaging#firebasecloudmessaging_setautoinitenabled)).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCloudMessaging_SetAutoInitEnabled

Enables or disables auto-initialization of Firebase Cloud Messaging.

When enabled, Firebase Cloud Messaging generates a registration token on app startup if there is no valid one (see [FirebaseCloudMessaging_GetToken](cloud_messaging#firebasecloudmessaging_gettoken)) and periodically sends data to the Firebase backend to validate the token. This setting is persistent across app restarts.

> [!NOTE]
>
>  By default, Firebase Cloud Messaging auto-initialization is enabled.

<br>

**Syntax:**

> ```gml
> FirebaseCloudMessaging_SetAutoInitEnabled(enabled)
> ```

|Argument|Type|Description|
|----|----|----|
|enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether auto-initialization should be turned on or off.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
if (FirebaseCloudMessaging_IsAutoInitEnabled())
{
    FirebaseCloudMessaging_SetAutoInitEnabled(false);
}
```
The code above checks if auto-initialization is enabled (using the [FirebaseCloudMessaging_IsAutoInitEnabled](cloud_messaging#firebasecloudmessaging_isautoinitenabled) function) and if it is disables it.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCloudMessaging_SubscribeToTopic

Subscribes the user to the given topic in the background. The subscription operation is persistent and will keep retrying until it is successful. This uses the FCM registration token to identify the app instance, generating one if it does not exist (see [FirebaseCloudMessaging_GetToken](cloud_messaging#firebasecloudmessaging_gettoken)), which periodically sends data to the Firebase backend when auto-init is enabled. To delete the data, delete the token (see [FirebaseCloudMessaging_DeleteToken](cloud_messaging#firebasecloudmessaging_deletetoken)).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseCloudMessaging_SubscribeToTopic(topic)
> ```

|Argument|Type|Description|
|----|----|----|
|topic|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the topic to subscribe to.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The constant `"FirebaseCloudMessaging_SubscribeToTopic"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function task succeeded.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of topic subscription requested.|

<br>

**Example:**

```gml
FirebaseCloudMessaging_SubscribeToTopic("my_awesome_topic");
```
In the code above we request a subscription to a topic (`"my_awesome topic"`). The function callback can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if(async_load[?"type"] == "FirebaseCloudMessaging_SubscribeToTopic")
{
    var _topic = async_load[? "topic"];

    if(async_load[?"success"])
    {
        show_debug_message("Subscription to " + _topic + " SUCCEEDED");
    }
    else
    {
        show_debug_message("Subscription to " + _topic + " FAILED");
    }
}
```
The code above matches the response against the correct event **type**, and if the tasks succeeds it stores the topic value in a local variable (`_topic`) and logs the success of the operation.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCloudMessaging_UnsubscribeFromTopic

Unsubscribes from a previously subscribed topic (see [FirebaseCloudMessaging_SubscribeToTopic](cloud_messaging#firebasecloudmessaging_subscribetotopic)) in the background. The unsubscribe operation is persistent and will keep retrying until it is completed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseCloudMessaging_UnsubscribeFromTopic(topic)
> ```

|Argument|Type|Description|
|----|----|----|
|topic|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the topic to unsubscribe from.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The constant `"FirebaseCloudMessaging_UnsubscribeFromTopic"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function task succeeded.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of topic subscription requested.|

<br>

**Example:**

```gml
FirebaseCloudMessaging_UnsubscribeFromTopic("my_awesome_topic");
```
In the code above we request for the subscription to the topic `"my_awesome topic"` to be canceled. The function callback can be caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if(async_load[?"type"] == "FirebaseCloudMessaging_UnsubscribeFromTopic")
{
    var _topic = async_load[? "topic"];

    if(async_load[?"success"])
    {
        show_debug_message("Subscription removed successfully");
    }
    else
    {
        show_debug_message("Subscription could not be removed");
    }
}
```
The code above matches the response against the correct event **type**, and if the tasks succeeds it stores the topic value in a local variable (`_topic`) and logs the success of the operation.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseCloudMessaging_RequestPermission

This function requests the necessary permissions for remote notifications on iOS and registers to receive them if the permissions could be successfully obtained.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseCloudMessaging_RequestPermission()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseCloudMessaging_RequestPermission"`|
|state|[FIREBASECLOUDMESSAGING_STATE](cloud_messaging#firebasecloudmessaging_state)|The state of the permission request|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message, if permissions weren't granted|

<br>

**Example:**

```gml
/// Function Call
FirebaseCloudMessaging_RequestPermission();
```
First the function is called to request permissions for remote notifications.

```gml
/// Async Social Event
switch(async_load[?"type"])
{
    case "FirebaseMessaging_OnNewToken":
        show_debug_message("FCM OnNewToken: " + async_load[?"value"]);
	   break;

    case "FirebaseCloudMessaging_RequestPermission":
        switch(async_load[?"state"])
        {
            case FIREBASECLOUDMESSAGING_STATE_GRANTED:
                show_debug_message("Notifications Granted");
            break;

            case FIREBASECLOUDMESSAGING_STATE_NOT_GRANTED:
                show_debug_message("Notifications Not Granted");
            break;

            case FIREBASECLOUDMESSAGING_STATE_AUTHORIZED:
                show_debug_message("Notifications Authorized");
            break;

            case FIREBASECLOUDMESSAGING_STATE_DENIED:
                show_debug_message("Notifications Denied");
            break;
        }

    break;
}
```
In the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) a debug message is output to inform about the state of the permission request.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FIREBASECLOUDMESSAGING_STATE

This set of constants represent the various states of a permission request.

These constants are referenced by the following functions:

* [FirebaseCloudMessaging_RequestPermission](cloud_messaging#firebasecloudmessaging_requestpermission)

<br>

|Member|Description|
|----|----|
|`FIREBASECLOUDMESSAGING_STATE_GRANTED`|The permissions were granted|
|`FIREBASECLOUDMESSAGING_STATE_NOT_GRANTED`|The permissions weren't granted|
|`FIREBASECLOUDMESSAGING_STATE_AUTHORIZED`|Already authorised|
|`FIREBASECLOUDMESSAGING_STATE_DENIED`|The permissions were denied|

<br>
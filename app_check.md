<a id="top"></a>

# **App Check**

> **Reference**: [Firebase App Check](https://firebase.google.com/docs/app-check)

This module adds support for Firebase App Check to your game.

App Check is a Firebase feature used to make sure that requests originate from an authentic instance of your app or from an authentic, untampered device.
It works by attaching an attestation to every request made to the Firebase APIs. Requests from clients without a valid attestation will be rejected, as will any request originating from an app or platform you haven't authorised.

> [!WARNING]
>
>  The Debug providers should **only** be used in debug builds and should never be used in a production version of your game!

## Guides

These are the guides for the App Check extension:

* [App Check Guide](guides_app_check)

## Functions

These are the functions in the App Check module:

* [FirebaseAppCheck_GetToken](app_check#firebaseappcheck_gettoken)
* [FirebaseAppCheck_LimitedUseToken](app_check#firebaseappcheck_limitedusetoken)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAppCheck_GetToken

This function requests a Firebase App Check token.

> [!NOTE]
>
>  This method should be used **only** if you need to authorise requests to a non-Firebase backend. Requests to Firebase backends are authorised automatically if configured.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAppCheck_GetToken(force_refresh)
> ```

|Argument|Type|Description|
|----|----|----|
|force_refresh|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the token should be refreshed automatically|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAppCheck_GetToken"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether a token could be retrieved successfully|
|token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The token string (only present when `success` is `true`)|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAppCheck_LimitedUseToken

This function gets a limited use App Check token intended for use with non-Firebase backend endpoints that are protected with [Replay Protection](https://firebase.google.com/docs/app-check/custom-resource-backend#replay-protection).

This method does not affect the token generation behaviour of the [FirebaseAppCheck_GetToken](app_check#firebaseappcheck_gettoken) function.

> [!NOTE]
>
>  This method should be used **only** if you need to authorise requests to a non-Firebase backend. Requests to Firebase backends are authorised automatically if configured.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAppCheck_LimitedUseToken()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAppCheck_LimitedUseToken"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether a token could be retrieved successfully|
|token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The token string (only present when `success` is `true`)|

<br>

<br>
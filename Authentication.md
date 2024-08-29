<a id="top"></a>

# **Authentication**

![](assets/authenticationBanner.png)

Firebase Authentication provides backend services, easy-to-use SDKs, and ready-made UI libraries to authenticate users to your app. It supports authentication using passwords, phone numbers, popular federated identity providers like Google, Facebook and Twitter, and more.
Check the [official page](https://firebase.google.com/docs/auth) for more information.

## Setup

> [!NOTE]
>
>  The **SDK** version is only available for Android, iOS and Web targets; if you're targeting other devices please follow the steps for **REST API**.

Before starting to use any Firebase extensions, you are required to follow some initial configuration steps.

* [Create Project](guides_analytics#Create_Project) (skip this if you already have a project)
* [Firebase Console](guides_authentication#Firebase_Console) (enabling Firebase Authentication)
* [Platform Setup](guides_authentication#Platform_Setup) (configure SDKs or REST API)

## Compatibility

Below is the GameMaker compatibility table for each provider depending on the target platform (keep in mind that the **REST API** can be used on every platform).

|Provider|Android|iOS|Web|REST API|
|----|----|----|----|----|
|Custom|yes|yes|yes|yes|
|Anonymous|yes|yes|yes|yes|
|Email/Password|yes|yes|yes|yes|
|Phone|yes|yes|yes|yes|
|Google|yes|yes|yes|yes|
|Apple|yes|yes|yes|yes|
|Facebook|yes|yes|yes|yes|
|Google Play|yes|no|no|yes|
|GameCenter|no|yes|no|no|

## Auth Configuration

These are the available authentication setup guides that you can follow to implement the desired authentication method in your project.

* [Apple Authentication](logins_authentication#Apple_Authentication)
* [Custom Authentication](logins_authentication#Custom_Authentication)
* [Email Authentication](logins_authentication#Email_Authentication)
* [Facebook Authentication](logins_authentication#Facebook_Authentication)
* [GameCenter Authentication](logins_authentication#GameCenter_Authentication)
* [Google Authentication](logins_authentication#Google_Authentication)
* [Google Play Services Authentication](logins_authentication#Google_Play_Services_Authentication)
* [Phone Authentication](logins_authentication#Phone_Authentication)

## Functions

The functions listed here are given for working with Firebase Authentication extension.

These functions are only available on SDK targets (Android, iOS, Web). Check the **compatibility** table above.

* [FirebaseAuthentication_ChangeDisplayName](authentication#firebaseauthentication_changedisplayname)
* [FirebaseAuthentication_ChangeEmail](authentication#firebaseauthentication_changeemail)
* [FirebaseAuthentication_ChangePassword](authentication#firebaseauthentication_changepassword)
* [FirebaseAuthentication_ChangePhotoURL](authentication#firebaseauthentication_changephotourl)
* [FirebaseAuthentication_DeleteAccount](authentication#firebaseauthentication_deleteaccount)
* [FirebaseAuthentication_GetDisplayName](authentication#firebaseauthentication_getdisplayname)
* [FirebaseAuthentication_GetEmail](authentication#firebaseauthentication_getemail)
* [FirebaseAuthentication_GetEmailVerified](authentication#firebaseauthentication_getemailverified)
* [FirebaseAuthentication_GetIdToken](authentication#firebaseauthentication_getidtoken)
* [FirebaseAuthentication_GetLocalId](authentication#firebaseauthentication_getlocalid)
* [FirebaseAuthentication_GetPhotoUrl](authentication#firebaseauthentication_getphotourl)
* [FirebaseAuthentication_GetProviderUserInfo](authentication#firebaseauthentication_getprovideruserinfo)
* [FirebaseAuthentication_GetUID](authentication#firebaseauthentication_getuid)
* [FirebaseAuthentication_GetUserData_raw](authentication#firebaseauthentication_getuserdata_raw)
* [FirebaseAuthentication_LinkWithEmailPassword](authentication#firebaseauthentication_linkwithemailpassword)
* [FirebaseAuthentication_LinkWithOAuthCredential](authentication#firebaseauthentication_linkwithoauthcredential)
* [FirebaseAuthentication_LinkWithPhoneNumber](authentication#firebaseauthentication_linkwithphonenumber)
* [FirebaseAuthentication_ReauthenticateWithEmail](authentication#firebaseauthentication_reauthenticatewithemail)
* [FirebaseAuthentication_ReauthenticateWithOAuth](authentication#firebaseauthentication_reauthenticatewithoauth)
* [FirebaseAuthentication_ReauthenticateWithPhoneNumber](authentication#firebaseauthentication_reauthenticatewithphonenumber)
* [FirebaseAuthentication_RecaptchaParams](authentication#firebaseauthentication_recaptchaparams)
* [FirebaseAuthentication_RefreshUserData](authentication#firebaseauthentication_refreshuserdata)
* [FirebaseAuthentication_SendEmailVerification](authentication#firebaseauthentication_sendemailverification)
* [FirebaseAuthentication_SendPasswordResetEmail](authentication#firebaseauthentication_sendpasswordresetemail)
* [FirebaseAuthentication_SendVerificationCode](authentication#firebaseauthentication_sendverificationcode)
* [FirebaseAuthentication_SignIn_Anonymously](authentication#firebaseauthentication_signin_anonymously)
* [FirebaseAuthentication_SignIn_Email](authentication#firebaseauthentication_signin_email)
* [FirebaseAuthentication_SignIn_OAuth](authentication#firebaseauthentication_signin_oauth)
* [FirebaseAuthentication_SignInWithCustomToken](authentication#firebaseauthentication_signinwithcustomtoken)
* [FirebaseAuthentication_SignInWithPhoneNumber](authentication#firebaseauthentication_signinwithphonenumber)
* [FirebaseAuthentication_SignOut](authentication#firebaseauthentication_signout)
* [FirebaseAuthentication_SignUp_Email](authentication#firebaseauthentication_signup_email)
* [FirebaseAuthentication_UnlinkProvider](authentication#firebaseauthentication_unlinkprovider)
* [SDKFirebaseAuthentication_LinkWithGameCenter](authentication#sdkfirebaseauthentication_linkwithgamecenter)
* [SDKFirebaseAuthentication_LinkWithProvider](authentication#sdkfirebaseauthentication_linkwithprovider)
* [SDKFirebaseAuthentication_ReauthenticateWithGameCenter](authentication#sdkfirebaseauthentication_reauthenticatewithgamecenter)
* [SDKFirebaseAuthentication_ReauthenticateWithProvider](authentication#sdkfirebaseauthentication_reauthenticatewithprovider)
* [SDKFirebaseAuthentication_SignIn_GameCenter](authentication#sdkfirebaseauthentication_signin_gamecenter)
* [SDKFirebaseAuthentication_SignInWithProvider](authentication#sdkfirebaseauthentication_signinwithprovider)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_ChangeDisplayName

This function changes a user's display name and returns a listener identifier that can be used for tracking progress on the request.

> [!WARNING]
>
>  This function call requires re-authentication.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_ChangeDisplayName(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The new display name to be assigned to the current user.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_ChangeDisplayName"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ChangeDisplayName("YoYoUser");
```
In the code above we initiate a task to change the display name of the user. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_ChangeDisplayName")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("The display name was changed.");
    }
    else
    {
        show_debug_message("There was an error changing the display name.");
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_ChangeEmail

This function changes a user's email and returns a listener identifier that can be used for tracking progress on the request.

> [!WARNING]
>
>  This function call requires re-authentication.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_ChangeEmail(email)
> ```

|Argument|Type|Description|
|----|----|----|
|email|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The new email address to be assigned to the current user.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_ChangeEmail"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ChangeEmail("YoYoUser@yoyo.com");
```
In the code above we initiate a task to change the email of the user. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_ChangeEmail")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("The email was changed.");
    }
    else
    {
        show_debug_message("There was an error changing the email.");
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_ChangePassword

This function changes a user's password and returns a listener identifier that can be used for tracking progress on the request.

> [!WARNING]
>
>  This function call requires re-authentication.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_ChangePassword(password)
> ```

|Argument|Type|Description|
|----|----|----|
|password|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The new password for the current user account.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_ChangePassword"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ChangePassword("Password123!");
```
In the code above we initiate a task to change the password of the user. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_ChangePassword")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("The email was changed.");
    }
    else
    {
        show_debug_message("There was an error changing the email.");
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_ChangePhotoURL

This function changes a user's photo URL and returns a listener identifier that can be used for tracking progress on the request.

> [!WARNING]
>
>  This function call requires re-authentication.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_ChangePhotoURL(url)
> ```

|Argument|Type|Description|
|----|----|----|
|url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The new photo url to be assign to the current user account.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_ChangePhotoURL"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ChangePhotoURL(global.photoURL);
```
In the code above we initiate a task to change the photo URL of the user to a new value store in a global variable (`global.photoURL`). The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_ChangePhotoURL")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("The photo URL was changed.");
    }
    else
    {
        show_debug_message("There was an error changing the photo URL.");
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_DeleteAccount

This function deletes the current user account and returns a listener identifier that can be used for tracking progress on the request.

> [!WARNING]
>
>  This function call requires re-authentication.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_DeleteAccount()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_DeleteAccount"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_DeleteAccount();
```
In the code above we initiate a task to delete the current user account. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_DeleteAccount")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("The account was deleted.");
    }
    else
    {
        show_debug_message("There was an error deleting the account.");
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_GetDisplayName

This function returns the display name of the current user.

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_GetDisplayName()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _displayName = FirebaseAuthentication_GetDisplayName();
```
The code above will retrieve the current user's display name and store it in a local variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_GetEmail

This function returns the email of the current user.

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_GetEmail()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _email = FirebaseAuthentication_GetEmail();
```
The code above will retrieve the current user's email and store it in a local variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_GetEmailVerified

This function returns whether or not the email of the current user is verified.

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_GetEmailVerified()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _emailVerified = FirebaseAuthentication_GetEmailVerified();

if (!_emailVerified)
{
    listenerId = FirebaseAuthentication_SendEmailVerification();
}
```
The code above will check if the current user's email is verified, and if it's not, it'll call [FirebaseAuthentication_SendEmailVerification](authentication#firebaseauthentication_sendemailverification) to start the verification process.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_GetIdToken

This function requests a callback to get the current **idToken** and returns a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_GetIdToken()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_GetIdToken"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The idToken (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_GetIdToken();
```
In the code above we request for the current session's **idToken**. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_ReauthenticateWithEmail")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(json_parse(async_load[? "value"]));
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_GetLocalId

This function returns the local identifier (uid) of the current user.

> [!NOTE]
>
>  This function returns the same value as [FirebaseAuthentication_GetUID](authentication#firebaseauthentication_getuid).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_GetLocalId()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _uid = FirebaseAuthentication_GetLocalId();
```
The code above will retrieve the local identifier (uid) of the current user and store it in a local variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_GetPhotoUrl

This function returns the URL of the current user's photo.

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_GetPhotoUrl()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _photoUrl = FirebaseAuthentication_GetPhotoUrl();
```
The code above will retrieve current user's photo URL and store it in a local variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_GetProviderUserInfo

This function returns an array of structs with the information of each provider of the current user (or an empty string if unavailable).
Below is a sample of the returned information string parsed as an array (using the [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) function) for a user authenticated with Apple, Facebook, Google Play Games and Phone.

```gml
[
    {
        "email":"**@privaterelay.appleid.com",
        "providerId":"apple.com",
        "rawId":"**",
        "federatedId":"**"
    },
    {
        "displayName":"**",
        "photoUrl":"https:**",
        "providerId":"facebook.com",
        "rawId":"**",
        "federatedId":"**"
    },
    {
        "displayName":"**",
        "photoUrl":"https:**",
        "providerId":"playgames.google.com",
        "rawId":"**",
        "federatedId":"**"
    },
    {
        "phoneNumber":"**",
        "providerId":"phone"
    }
]
```

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_GetProviderUserInfo()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _providerUserInfo = FirebaseAuthentication_GetProviderUserInfo();
```
The code above will return a JSON formatted string of an array containing provider information.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_GetUID

This function returns the unique identifier (uid) of the current user.

> [!NOTE]
>
>  This function returns the same value as [FirebaseAuthentication_GetLocalId](authentication#firebaseauthentication_getlocalid).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_GetUID()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _uid = FirebaseAuthentication_GetUID();
```
The code above will retrieve the unique identifier (`_uid`) of the current user and stores it in a local variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_GetUserData_raw

This function returns a raw user representation as a JSON formatted string.
Below is a sample of the returned information string parsed as a struct (using the [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) function) with information for some of the supported providers: Apple, Facebook, Google Play Games and Phone.

```gml
{
   "kind":"identitytoolkit#GetAccountInfoResponse",
   "users":[
      {
         "email":"**",
         "localId":"**8",
         "emailVerified":true,
         "phoneNumber":true,
         "providerUserInfo":[
            {
               "email":"**@privaterelay.appleid.com",
               "providerId":"apple.com",
               "rawId":"**",
               "federatedId":"**"
            },
            {
               "displayName":"**",
               "photoUrl":"https:**",
               "providerId":"facebook.com",
               "rawId":"**",
               "federatedId":"**"
            },
            {
               "displayName":"**",
               "photoUrl":"https:**",
               "providerId":"playgames.google.com",
               "rawId":"**",
               "federatedId":"**"
            },
            {
               "phoneNumber":"**",
               "providerId":"phone"
            }
         ]
      }
   ]
}
```
> [!NOTE]
>
>  It is recommended to use one of the `FirebaseAuthentication_Get*` functions to get the information you need.

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_GetUserData_raw(arg)
> ```

|Argument|Type|Description|
|----|----|----|
|arg|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The argument to be passed in|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _raw_user_data = FirebaseAuthentication_GetUserData_raw();
```
The code above will return a JSON formatted string of an array with raw user data.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_LinkWithEmailPassword

This function establishes a link between an email/password pair and the current user (used for [Email Authentication](logins_authentication#Email_Authentication) based authentication). The returned value is a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_LinkWithEmailPassword(email, pass)
> ```

|Argument|Type|Description|
|----|----|----|
|email|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The email to link the current user to.|
|pass|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The password to link to the current user account.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_LinkWithEmailPassword"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|User raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_LinkWithEmailPassword("super_user@example.com", "myPass123!");
```
In the code above we attempt to link the current user with a email/password pair. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_LinkWithEmailPassword")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(json_parse(async_load[? "value"]));
    }
    else
    {
        show_debug_message("There was an error linking email/pass to current user.");
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_LinkWithOAuthCredential

This function establishes a link between an OAuth credential and the current user  (used for [Apple Authentication](logins_authentication#Apple_Authentication), ?{page.logins_authentication#Facebook_Authentication}, [Google Authentication](logins_authentication#Google_Authentication) and [Google Play Services Authentication](logins_authentication#Google_Play_Services_Authentication) based authentications). The returned value is a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_LinkWithOAuthCredential(token, token_kind, provider, redirect_uri=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The provider token.|
|token_kind|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|One of the provided strings `"id_token"`, `"access_token"` or `"serverAuthCode"`|
|provider|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The provider identifier (e.g. `"apple.com"`, `"google.com"`, etc.)|
|redirect_uri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Only for REST API (can be checked on the Firebase Console for your provider)|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_LinkWithOAuthCredential"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|User raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_LinkWithOAuthCredential(token, token_kind, provider, redirect_uri);
```
In the code above we attempt to link the current user with an OAuth credential. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_LinkWithEmailPassword")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(json_parse(async_load[? "value"]));
    }
    else
    {
        show_debug_message("There was an error linking OAuth credential to current user.");
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_LinkWithPhoneNumber

This function establishes a link between a phone number and the current user. The returned value is a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_LinkWithPhoneNumber(phone, code, session_info)
> ```

|Argument|Type|Description|
|----|----|----|
|phone|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The phone number, including country number (i.e.: `"+44123456789"`)|
|code|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The code from the SMS.|
|session_info|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Session info from the re-catcha puzzle.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_LinkWithPhoneNumber"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|User raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_LinkWithPhoneNumber(phone, code, sessionInfo);
```
In the code above we attempt to link the current user with a phone number. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_LinkWithPhoneNumber")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(json_parse(async_load[? "value"]));
    }
    else
    {
        show_debug_message("There was an error linking phone number to current user.");
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_ReauthenticateWithEmail

This function re-authenticates the current user using an email/password (used for [Email Authentication](logins_authentication#Email_Authentication) based authentication). The returned value is a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_ReauthenticateWithEmail(email, pass)
> ```

|Argument|Type|Description|
|----|----|----|
|email|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The email to link the current user to.|
|pass|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The password to link to the current user account.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_ReauthenticateWithEmail"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|User raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ReauthenticateWithEmail("super_user@example.com", "myPass123!");
```
In the code above we attempt to re-authenticate the current user with a email/password pair. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_ReauthenticateWithEmail")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(json_parse(async_load[? "value"]));
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_ReauthenticateWithOAuth

This function re-authenticates the current user using an OAuth credential (used for [Apple Authentication](logins_authentication#Apple_Authentication), [Facebook Authentication](logins_authentication#Facebook_Authentication), [Google Authentication](logins_authentication#Google_Authentication) and [Google Play Services Authentication](logins_authentication#Google_Play_Services_Authentication)). The returned value is a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_ReauthenticateWithOAuth(token, token_kind, provider, redirect_uri)
> ```

|Argument|Type|Description|
|----|----|----|
|token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The provider token.|
|token_kind|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|One of the provided strings `"id_token"` or `"access_token"` or `"serverAuthCode"`|
|provider|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The provider identifier (i.e.: `"apple.com"`, `"google.com"`, etc.)|
|redirect_uri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Only for REST API (can be checked on the Firebase Console for your provider)|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_ReauthenticateWithOAuth"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|User raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ReauthenticateWithOAuth(token, token_kind, provider, redirect_uri);
```
In the code above we attempt to re-authenticate the current user with an OAuth credential. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_ReauthenticateWithOAuth")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(json_parse(async_load[? "value"]));
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_ReauthenticateWithPhoneNumber

This function re-authenticates the current user using a phone number. The returned value is a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_ReauthenticateWithPhoneNumber(phone, code, session_info)
> ```

|Argument|Type|Description|
|----|----|----|
|phone|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The phone number, including country number (i.e.: `"+44123456789"`)|
|code|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The code from the SMS.|
|session_info|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Session info from the re-catcha puzzle.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_ReauthenticateWithPhoneNumber"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|User raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ReauthenticateWithPhoneNumber(phone, code, sessionInfo);
```
In the code above we try to re-authenticate the current user with a phone number. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_ReauthenticateWithPhoneNumber")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(json_parse(async_load[? "value"]));
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_RecaptchaParams

This function requests a **recaptchaSiteKey** and returns a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_RecaptchaParams()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_RecaptchaParams"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with **recaptchaSiteKey** (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_RecaptchaParams();
```
In the code above we attempt to get the recaptcha parameters that can be used for phone number authentication (see [FirebaseAuthentication_LinkWithPhoneNumber](authentication#firebaseauthentication_linkwithphonenumber)). The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "FirebaseAuthentication_RecaptchaParams")
{
    if (async_load[? "status"] == 200)
    {
        var data = json_decode(async_load[? "value"]);
        var recaptchaSiteKey = data.recaptchaSiteKey;
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_RefreshUserData

This function can be used to refresh the user data and returns a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_RefreshUserData()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_RefreshUserData"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with the **recaptchaSiteKey** value (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_RefreshUserData();
```
In the code above we attempt to refresh the current user's data. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_RefreshUserData")
{
    if (async_load[? "status"] == 200)
    {
        var data = json_decode(async_load[? "value"]);
        show_debug_message(data);
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_SendEmailVerification

This function sends an email verification to the current user (used for [Email Authentication](logins_authentication#Email_Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_SendEmailVerification(email)
> ```

|Argument|Type|Description|
|----|----|----|
|email|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The email to be verified.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_SendEmailVerification"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SendEmailVerification();
```
In the code above we attempt to send an email verification to the current user. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_RefreshUserData")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Email verification succeeded");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_SendPasswordResetEmail

This function sends a password reset email to the current user (used for [Email Authentication](logins_authentication#Email_Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_SendPasswordResetEmail(email)
> ```

|Argument|Type|Description|
|----|----|----|
|email|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The email to send the password reset email to.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_SendPasswordResetEmail"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The return value (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SendPasswordResetEmail("myemail@example.com");
```
In the code above we attempt to send a password reset email to the current user. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_SendPasswordResetEmail")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Email verification succeeded");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_SendVerificationCode

This function sends a verification code and requests for a **sessionInfo**  key (used for [Phone Authentication](logins_authentication#Phone_Authentication) based authentication), it then returns a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_SendVerificationCode(phoneNumber, recaptchaToken)
> ```

|Argument|Type|Description|
|----|----|----|
|phoneNumber|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The phone number to send the verification code to, including country code (i.e.: `"+44123456789"`)|
|recaptchaToken|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The recaptcha token (obtained from solving the reCAPTCHA puzzle).|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_SendVerificationCode"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with the **sessionInfo**  **value (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SendVerificationCode(phoneNumber, recaptchaToken);
```
In the code above we attempt to send a verification code to the current user. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_SendVerificationCode")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Verification code sent!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_SignIn_Anonymously

This function signs in a user anonymously and returns a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_SignIn_Anonymously()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_SignIn_Anonymously"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with the user's raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SignIn_Anonymously();
```
In the code above we attempt to sign in the current user anonymously. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_SignIn_Anonymously")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Signed in successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_SignIn_Email

This function signs in a user with an email and password (used for [Email Authentication](logins_authentication#Email_Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_SignIn_Email(email, pass)
> ```

|Argument|Type|Description|
|----|----|----|
|email|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The email to sign in with.|
|pass|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The password associated with the email above (not the actual email's password).|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_SignIn_Email"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with the user's raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SignIn_Email("myemail@example.com", "mypass123!");
```
In the code above we attempt to sign in the current user using an email/password. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_SignIn_Email")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Signed in successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_SignIn_OAuth

This function signs in a user with an OAuth credential (used for [Apple Authentication](logins_authentication#Apple_Authentication), [Facebook Authentication](logins_authentication#Facebook_Authentication), [Google Authentication](logins_authentication#Google_Authentication) and [Google Play Services Authentication](logins_authentication#Google_Play_Services_Authentication) based authentications) and returns a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_SignIn_OAuth(token, token_kind, provider, redirect_uri=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The provider token.|
|token_kind|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|One of the provided strings `"id_token"`, `"access_token"` or `"serverAuthCode"`|
|provider|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The provider identifier (i.e.: `"apple.com"`, `"google.com"`, etc.)|
|redirect_uri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The redirect URI if using REST API (can be checked on the Firebase Console for your provider)|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_SignIn_OAuth"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with the user's raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SignIn_OAuth(token, token_kind, provider, redirect_uri);
```
In the code above we attempt to sign in the current user using an OAuth credential. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseAuthentication_SignIn_OAuth")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Signed in successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event **type**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_SignInWithCustomToken

This function tries to sign in a user with a given custom token. Use this function after you retrieve a Firebase Auth Custom Token from your server (used with [Custom Authentication](logins_authentication#Custom_Authentication)). The function returns a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_SignInWithCustomToken(customToken)
> ```

|Argument|Type|Description|
|----|----|----|
|customToken|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's Firebase custom token.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_SignInWithCustomToken"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with the user's raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SignIn_OAuth(token, token_kind, provider, redirect_uri);
```
In the code above we attempt to sign in the current user using an OAuth credential. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Signed in successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event listener **id**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_SignInWithPhoneNumber

This function signs in a user with a phone number (used for [Phone Authentication](logins_authentication#Phone_Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_SignInWithPhoneNumber(phone, code, session_info)
> ```

|Argument|Type|Description|
|----|----|----|
|phone|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The phone number, including country code (i.e.: `"+44123456789"`)|
|code|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The code from the SMS.|
|session_info|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Session info from the re-captcha puzzle.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_SignInWithPhoneNumber"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with the user's raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SignInWithPhoneNumber(phone, code, sessionInfo);
```
In the code above we attempt to sign in the current user using a phone number. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Signed in successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event listener **id**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_SignOut

This function signs out the current user.

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_SignOut()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebaseAuthentication_SignOut();
```
The code above will log the current user out of the Firebase Authentication system.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_SignUp_Email

This function signs up a user with an email and password (used for [Email Authentication](logins_authentication#Email_Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_SignUp_Email(email, pass)
> ```

|Argument|Type|Description|
|----|----|----|
|email|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The email to to be used during sign-up.|
|pass|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The password to be associated with the email provided (not the actual email's password)|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_SignUp_Email"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with the user's raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SignUp_Email("myemail@example.com", "mypass123!");
```
In the code above we attempt to sign up the current user using an email and password. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Signed up successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event listener **id**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseAuthentication_UnlinkProvider

This function unlinks a provider from the current user and returns a listener identifier that can be used for tracking progress on the request.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> FirebaseAuthentication_UnlinkProvider(provider_identifer)
> ```

|Argument|Type|Description|
|----|----|----|
|provider_identifer|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The provider identifier (e.g. `"apple.com"`, `"google.com"`, `"phone"`, etc.)|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_UnlinkProvider"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_UnlinkProvider("apple.com");
```
In the code above we attempt to unlink the provider `"apple.com"` from the current user. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Unliked provider successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event listener **id**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SDKFirebaseAuthentication_LinkWithGameCenter

This function links a Game Center account to the current user (used for [GameCenter Authentication](logins_authentication#GameCenter_Authentication)) based authentication) and returns a listener identifier that can be used for tracking progress on the request.

> [!WARNING]
>
>  This function is only available on iOS.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> SDKFirebaseAuthentication_LinkWithGameCenter()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_LinkWithGameCenter"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with the user's raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_LinkWithGameCenter();
```
In the code above we attempt to link the current user to a game center account. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Account linked successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event listener **id**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SDKFirebaseAuthentication_LinkWithProvider

This function links the user account with a specific provider (the user needs to be signed in) and returns a listener identifier that can be used for tracking progress on the request.

> [!WARNING]
>
>  This function is only available on Android, iOS and Web.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> SDKFirebaseAuthentication_LinkWithProvider(provider)
> ```

|Argument|Type|Description|
|----|----|----|
|provider|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The provider identifier (i.e.: `"apple.com"`, `"google.com"`, etc.)|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"SDKFirebaseAuthentication_LinkWithProvider"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with the user's raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = SDKFirebaseAuthentication_LinkWithProvider("apple.com");
```
In the code above we attempt to link the current user to the `"apple.com"` provider (see [Apple Authentication](logins_authentication#Apple_Authentication) for more information on this authentication method). The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Account linked successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event listener **id**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SDKFirebaseAuthentication_ReauthenticateWithGameCenter

This function re-authenticates the user using a Game Center account (used for [GameCenter Authentication](logins_authentication#GameCenter_Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.

> [!WARNING]
>
>  This function is only available on iOS.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> SDKFirebaseAuthentication_ReauthenticateWithGameCenter()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseAuthentication_ReauthenticateWithGameCenter"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with the user's raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ReauthenticateWithGameCenter();
```
In the code above we attempt to re-authenticate the current user using a game center account. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Account linked successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event listener **id**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SDKFirebaseAuthentication_ReauthenticateWithProvider

This function re-authenticates the user account with a specific provider (the user needs to be signed in) and returns a listener identifier that can be used for tracking progress on the request.

> [!WARNING]
>
>  This function is only available on Android, iOS and Web.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> SDKFirebaseAuthentication_ReauthenticateWithProvider(provider)
> ```

|Argument|Type|Description|
|----|----|----|
|provider|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The provider identifier (i.e.: `"apple.com"`, `"google.com"`, etc.)|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"SDKFirebaseAuthentication_ReauthenticateWithProvider"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with the user's raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = SDKFirebaseAuthentication_ReauthenticateWithProvider("apple.com");
```
In the code above we attempt to re-authenticate the current user to the `"apple.com"` provider (see [Apple Authentication](logins_authentication#Apple_Authentication) for more information on this authentication method). The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Account re-authenticated successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event listener **id**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SDKFirebaseAuthentication_SignIn_GameCenter

This function signs in the current user with a Game Center account (used for [GameCenter Authentication](logins_authentication#GameCenter_Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.

> [!WARNING]
>
>  This function is only available on iOS.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> SDKFirebaseAuthentication_SignIn_GameCenter()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"SDKFirebaseAuthentication_SignIn_GameCenter"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with the user's raw data (if status == 200)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = SDKFirebaseAuthentication_SignIn_GameCenter();
```
In the code above we attempt to sign in the current using a game center account. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Account linked successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event listener **id**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SDKFirebaseAuthentication_SignInWithProvider

This function signs in the user using the browser account native to a specific provider and returns a listener identifier that can be used for tracking progress on the request.

> [!WARNING]
>
>  This function is only available on Android, iOS and Web.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> SDKFirebaseAuthentication_SignInWithProvider(provider)
> ```

|Argument|Type|Description|
|----|----|----|
|provider|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The provider identifier (i.e.: `"apple.com"`, `"google.com"`, etc)|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"SDKFirebaseAuthentication_SignInWithProvider"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string with the user's raw data|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = SDKFirebaseAuthentication_SignInWithProvider("apple.com");
```
In the code above we attempt to sign in the current user using the `"apple.com"` provider (see [Apple Authentication](logins_authentication#Apple_Authentication) for more information on this authentication method). The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("User signed in successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
The code above matches the response against the correct event listener **id**, checks for a **status** value of `200` meaning that it was successful and logs the result of the task.

<br>

<br>
<a id="top"></a>

# **Realtime Database**

![](assets/realtimeBanner.png)

The Firebase Realtime Database is a cloud-hosted database. Data in the Realtime Database is stored as JSON and synchronized in real time to every connected client. When you build cross-platform apps with the iOS, Android, and JavaScript SDKs, all of your clients share one Realtime Database instance and automatically receive updates with the newest data.
Check the [official page](https://firebase.google.com/docs/database) for more information.

## Setup

Before starting to use any Firebase extensions, you are required to follow some initial configuration steps.

> [!NOTE]
>
>  The **SDK** version is only available for the Android, iOS and Web targets; if you're targeting other devices, please follow the steps for **REST API**.

* [Create Project](guides_analytics#create-project) (skip this if you already have a project)
* [Firebase Console](guides_realtime#firebase-console) (enabling Firebase Realtime Database)
* [Platform Setup](guides_realtime#platform-setup) (configuring SDKs or REST API)

## Functions

The Firebase Realtime Database extension was implemented using a fluent-API (method chaining) approach and the entry point for interacting with the database is using the function [FirebaseRealTime](realtime#firebaserealtime), which will return a [dbEntryRef](realtime#dbentryref) of the database.
The following functions are given for working with Firebase Firestore extension:

* [FirebaseRealTime](realtime#firebaserealtime)
* [&lt;dbEntryRef&gt;.Child](realtime#dbentryrefchild)
* [&lt;dbEntryRef&gt;.Delete](realtime#dbentryrefdelete)
* [&lt;dbEntryRef&gt;.Exists](realtime#dbentryrefexists)
* [&lt;dbEntryRef&gt;.Listener](realtime#dbentryreflistener)
* [&lt;dbEntryRef&gt;.ListenerRemove](realtime#dbentryreflistenerremove)
* [&lt;dbEntryRef&gt;.ListenerRemoveAll](realtime#dbentryreflistenerremoveall)
* [&lt;dbEntryRef&gt;.Parent](realtime#dbentryrefparent)
* [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath)
* [&lt;dbEntryRef&gt;.Push](realtime#dbentryrefpush)
* [&lt;dbEntryRef&gt;.Set](realtime#dbentryrefset)
* [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread)

## Filter Functions

The functions given below should only be used for filtering data when reading from the database using the `Read()` function given above.

* [&lt;dbEntryRef&gt;.EndAt](realtime#dbentryrefendat)
* [&lt;dbEntryRef&gt;.EqualTo](realtime#dbentryrefequalto)
* [&lt;dbEntryRef&gt;.LimitToFirst](realtime#dbentryreflimittofirst)
* [&lt;dbEntryRef&gt;.LimitToLast](realtime#dbentryreflimittolast)
* [&lt;dbEntryRef&gt;.OrderByChild](realtime#dbentryreforderbychild)
* [&lt;dbEntryRef&gt;.OrderByKey](realtime#dbentryreforderbykey)
* [&lt;dbEntryRef&gt;.OrderByValue](realtime#dbentryreforderbyvalue)
* [&lt;dbEntryRef&gt;.StartAt](realtime#dbentryrefstartat)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [dbEntryRef](realtime#dbentryref)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebaseRealTime

This function is the entry point for database interactions using the Firebase Realtime Database extension.  It returns a **&lt; *dbEntryRef** &gt;* that can be further modified and configured using chained methods.

> [!NOTE]
>
>  The Firebase Realtime Database implements a fluent-API meaning almost all functions return **self** allowing them to be chained and for you to build complex database interactions while keeping the code clean and easy to follow. Entries in the database are structs and are referred to in this documentation as *dbEntryRef::* ** These, under the hood, are structs that point to a specific path in the database (they are NOT the actual entry).

<br>

**Syntax:**

> ```gml
> FirebaseRealTime(database=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|database|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Overwrite the default database|

<br>

 <br>

<br>

**Returns:**

> [dbEntryRef](realtime#dbentryref)

<br>

**Example:**

```gml
// 1) This will use the default database
FirebaseRealTime().Path("players/hero/hp").Set(100);

// 2) This will use a custom database url
FirebaseRealTime(dbUrl).Path("players/hero/hp").Set(100);
```
Above we have two database interaction examples. In the first one we create a reference to a database entry (`"players/hero/hp"`, using the chained method [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath) and afterwards we set that entry to the value `100` (using the method [&lt;dbEntryRef&gt;.Set](realtime#dbentryrefset)). The second example is very similar but we pass in a specific database URL (`dbUrl`) to the main function call; this is very powerful and allows the developer to have access as many different databases as needed.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.Listener

The method listens for changes to a given entry in the database. If you need to stop listening to changes you can use [&lt;dbEntryRef&gt;.ListenerRemove](realtime#dbentryreflistenerremove) for a specific database reference or [&lt;dbEntryRef&gt;.ListenerRemoveAll](realtime#dbentryreflistenerremoveall) to remove all listeners.

> [!WARNING]
>
>  When you no longer need to listen to changes make sure to remove the listeners, as not doing so can lead to memory leaks.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.Listener()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseRealTime_Listener"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path of the database reference.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) or [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The new value of the entry|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseRealTime("players/hero").Listener();
```
The code above starts listening for updates on the database entry (`"player/hero"`). If this reference gets updated, set or deleted an async event will be triggered. The function call will return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "FirebaseRealTime_Listener")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Changes were made to this entry");
    }
    else
    {
        var _errorMessage = async_load[? "errorMessage"];
    }
}
```
The code above matches the response against the correct event **type** and logs when changes are made to the database reference being listened to.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.Exists

This method checks if a reference exists on the database and returns a listener identifier for tracking purposes.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.Exists()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseRealTime_Exists"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path of the database reference.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|values|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the database path exists.|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message.|

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("myCollection/oldDoc").Exists();
```
In the code above we first get the reference to a database path (`"myCollection/oldDoc"`, using the function [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath)) and check if that entry exists in our database. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "FirebaseRealTime_Exists")
{
    if (async_load[? "status"] == 200 && async_load[? "values"])
    {
        show_debug_message("Database entry exists.");
    }
    else
    {
        var _errorMessage = async_load[?"errorMessage"];
    }
}
```
The code above matches the response against the correct event **type**, providing a success message if the entry exists in the database.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.Delete

This method deletes a reference on the database and returns a listener identifier for tracking purposes.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.Delete()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseRealTime_Delete"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path of the database reference.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("myCollection/oldDoc").Delete();
```
In the code above we first get the reference to a database path (`"myCollection/oldDoc"`, using the method [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath)) and then delete that entry. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "FirebaseRealTime_Delete")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Database entry was successfully deleted.");
    }
    else
    {
        var _errorMessage = async_load[?"errorMessage"];
    }
}
```
The code above matches the response against the correct event **type**, providing a success message if **status** is valid.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.ListenerRemove

This method removes a previously created listener (that was created using the function [&lt;dbEntryRef&gt;.Listener](realtime#dbentryreflistener)).

> [!TIP]
>
>  If you wish to remove all created listeners use the function [&lt;dbEntryRef&gt;.ListenerRemoveAll](realtime#dbentryreflistenerremoveall) instead.

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.ListenerRemove(listenerId)
> ```

|Argument|Type|Description|
|----|----|----|
|listenerId|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The listener Id to be removed.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
listenerId = FirebaseRealTime("players/hero").Listener();

// Some time later

FirebaseRealTime().ListenerRemove(listenerId);

```
The code sample above starts by creating a listener to a database entry reference (using the [&lt;dbEntryRef&gt;.Listener](realtime#dbentryreflistener) method). This function returns a listener ID (`listenerId`) and at a later stage we use that ID to remove the listener.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.ListenerRemoveAll

This method removes all previously created listeners (that were created using the function [&lt;dbEntryRef&gt;.Listener](realtime#dbentryreflistener)).

> [!TIP]
>
>  If you wish to remove a specific listener use the [&lt;dbEntryRef&gt;.ListenerRemove](realtime#dbentryreflistenerremove) instead.

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.ListenerRemoveAll()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
listenerId1 = FirebaseRealTime().Path("players/hero").Listener();
listenerId2 = FirebaseRealTime().Path("players/knight").Listener();

// Some time later
FirebaseRealTime().ListenerRemoveAll();
```
  The code above creates two listeners (using the [&lt;dbEntryRef&gt;.Listener](realtime#dbentryreflistener) function) on different database entries (using the [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath) method) and after some time it removes them all.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.Path

This method attaches a path reference to the current database's **&lt;dbEntryRef&gt;**.

> [!NOTE]
>
>  Paths are a representation of references in the database (i.e.: the path to get `"Opera X YoYoGames"` is `"Testing/String"`).

![](assets/realtimeNode.png)

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.Path(path)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path reference to the database entry.|

<br>

 <br>

<br>

**Returns:**

> [dbEntryRef](realtime#dbentryref)

<br>

**Example:**

```gml
FirebaseRealTime().Path("Testing/String").Read();
```
The code above first creates the reference to a database entry (`"Testing/String"`) and then reads that entry (using the [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) method).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.Child

This method appends the given relatives path to the current path of a Realtime Database &lt;dbEntryRef&gt; struct.

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.Child(path)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Relative child path|

<br>

 <br>

<br>

**Returns:**

> [dbEntryRef](realtime#dbentryref)

<br>

**Example:**

```gml
var _parentNode = "characters/player";
var _nodeRef = FirebaseRealTime().Path(_parentNode).Child("health");
```
The code sample above will create a &lt;dbNodeRef&gt; to the `"characters/player"` path (using the [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath) method) and afterwards append the relative path `"health"` to it, meaning the resulting reference (`nodeRef`) now points to the `"characters/player/health"` path.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.Parent

This method goes up the hierarchy to the parent path of the current &lt;dbEntryRef&gt; struct.

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.Parent()
> ```

<br>

 <br>

<br>

**Returns:**

> [dbEntryRef](realtime#dbentryref)

<br>

**Example:**

```gml
var _dbPath = "players/hero/name";
var _dbEntryRef = FirebaseRealTime().Path(dbPath).Parent().Child("magic").Set(99);
```
The code above creates a &lt;dbEntryRef&gt; to the `"players/hero/name"` path (using the [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath) function) and afterwards goes up to the parent path meaning the resulting reference (`dbEntryRef`) now points to the `"players/hero"` path. We then go into the child database entry (using the [&lt;dbEntryRef&gt;.Child](realtime#dbentryrefchild) method) and finally set this new reference (`"players/hero/magic"`) to the value `99` (using the [&lt;dbEntryRef&gt;.Set](realtime#dbentryrefset) method).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.Push

This method is useful for storing arrays inside the database. Database elements can be of type **string** , **real** or **struct** , meaning that arrays are not a valid type within a Firebase Realtime Database. This method attaches an auto-generated child location to the current database entry reference.

In this image below we can see the auto-generated keys in &quot;Testing/List&quot;.

![](assets/realtimePush.png)

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.Push()
> ```

<br>

 <br>

<br>

**Returns:**

> [dbEntryRef](realtime#dbentryref)

<br>

**Example:**

```gml
var _data = { health: 100, magic: 99 };
var _jsonData = json_stringify(_data);

FirebaseRealTime().Path("Enemies/List").Push().Set(_jsonData);
```
The code above first creates the reference to a database entry (`"Enemies/List"`, using the [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath) method) and then pushes a new auto-generated key into that reference (this is what emulates arrays/collections). Finally it sets that database entry with the previously created data (using the [&lt;dbEntryRef&gt;.Set](realtime#dbentryrefset) method).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.Read

This method reads the current database reference and returns a listener identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.Read()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseRealTime_Read"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path of the database reference.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) or [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The value being read|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("players/hero").Read();
```
The code above first gets the reference to a database entry (`"players/hero"`, using the [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath) method) and then reads that entry. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseRealTime_Read")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("The entry data is: " + async_load[? "value"]);
    }
    else
    {
        var _errorMessage = async_load[?"errorMessage"];
    }
}
```
The code above matches the response against the correct event **type**, providing the document **data** if the task succeeded.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.Set

This method creates or overwrites a database entry value of type  **real** ,  **string** , or **struct** (arrays are not a valid type) and returns a listener ID to be used for tracking purposes.

> [!TIP]
>
>  It's also possible to add a time-stamp value to the database entry if you set it to `{ .sv: "timestamp" }` (example below).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.Set(value)
> ```

|Argument|Type|Description|
|----|----|----|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) or [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The data to be set within the current database entry.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseRealTime_Set"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path of the database reference.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
// (1) Set value using a real
listenerId = FirebaseRealTime().Path("enemies/bat/health").Set(999);

// (2) Set value using a string
listenerId = FirebaseRealTime().Path("enemies/bat/name").Set("Monster");

// (3) Set value using a struct
var _data = { health: 100, magic: 99 };
listenerId = FirebaseRealTime().Path("enemies/bat").Set(_data);

// (4) Time stamps
var _data = {};
_data[$ ".sv"] = "timestamp";
listenerId = FirebaseRealTime().Path("enemies/bat/timestamp").Set(_data);
```
The code sample above provides three example for setting values in a database entry using a **real** , a **string** and a **struct** (a **timestamp** example is also provided). The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseRealTime_Set")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(".Set() function call succeeded!");
    }
    else
    {
        var _errorMessage = async_load[? "errorMessage"];
    }
}
```
The code above matches the response against the correct event **type** and logs the success of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.LimitToFirst

This function is a filter that should be used when performing a [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) operation or creating [&lt;dbEntryRef&gt;.Listener](realtime#dbentryreflistener) that is ordered in some way (see [&lt;dbEntryRef&gt;.OrderByChild](realtime#dbentryreforderbychild), [&lt;dbEntryRef&gt;.OrderByKey](realtime#dbentryreforderbykey) and [&lt;dbEntryRef&gt;.OrderByValue](realtime#dbentryreforderbyvalue)). The filter assures that the returned results stop after the first `amount` elements.

> [!NOTE]
>
>  This method will filter elements from the start of the ordered group; if you want to read from the end, use [&lt;dbEntryRef&gt;.LimitToLast](realtime#dbentryreflimittolast) instead.

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.LimitToFirst(amount)
> ```

|Argument|Type|Description|
|----|----|----|
|amount|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of results to read (from the start)|

<br>

 <br>

<br>

**Returns:**

> [dbEntryRef](realtime#dbentryref)

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("players/healthList").OrderByValue().LimitToFirst(5).Read();
```
The code above performs a read operation (using the [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) method) on the database reference `"players/healthList"` (using the [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath) method) ordered by the value (using the [&lt;dbEntryRef&gt;.OrderByValue](realtime#dbentryreforderbyvalue) method), returning only the first `5` results.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.OrderByChild

This method should be used when performing a [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) operation or creating a [&lt;dbEntryRef&gt;.Listener](realtime#dbentryreflistener), and orders the returned results by a child field `path` so they can be then filtered using one of the filtering methods (see [&lt;dbEntryRef&gt;.StartAt](realtime#dbentryrefstartat), [&lt;dbEntryRef&gt;.EndAt](realtime#dbentryrefendat), [&lt;dbEntryRef&gt;.EqualTo](realtime#dbentryrefequalto), [&lt;dbEntryRef&gt;.LimitToFirst](realtime#dbentryreflimittofirst) and[&lt;dbEntryRef&gt;.LimitToLast](realtime#dbentryreflimittolast)).

> [!NOTE]
>
>  The final result from the `Read()` call will not be sorted; the sort order is only used by any filter methods chained after this.

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.OrderByChild(path)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The path to the specified field to sort the values by.|

<br>

 <br>

<br>

**Returns:**

> [dbEntryRef](realtime#dbentryref)

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("enemies").OrderByChild("points").LimitToLast(5).Read();
```
The code above performs a read operation (using the [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) method) on the database reference `"enemies"` (using the [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath) method) ordered by the children `"points"`, returning only the last `5` results (using the[&lt;dbEntryRef&gt;.LimitToLast](realtime#dbentryreflimittolast) method).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.EqualTo

This function is a filter that should be used when performing a [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) operation or creating [&lt;dbEntryRef&gt;.Listener](realtime#dbentryreflistener) that is ordered in some way (see [&lt;dbEntryRef&gt;.OrderByChild](realtime#dbentryreforderbychild), [&lt;dbEntryRef&gt;.OrderByKey](realtime#dbentryreforderbykey) and [&lt;dbEntryRef&gt;.OrderByValue](realtime#dbentryreforderbyvalue)). The filter assures that the returned results have a specific value.

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.EqualTo(value)
> ```

|Argument|Type|Description|
|----|----|----|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to equal to.|

<br>

 <br>

<br>

**Returns:**

> [dbEntryRef](realtime#dbentryref)

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("players/healthList").OrderByValue().EqualTo(77).Read();
```
The code above performs a read operation (using the [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) method) on the database reference `"players/healthList"` (using the [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath) method) ordered by the value (using the [&lt;dbEntryRef&gt;.OrderByValue](realtime#dbentryreforderbyvalue) method), returning only values that are equal to `77`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.StartAt

This function is a filter that should be used when performing a [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) operation or creating a [&lt;dbEntryRef&gt;.Listener](realtime#dbentryreflistener) that is ordered in some way (see [&lt;dbEntryRef&gt;.OrderByChild](realtime#dbentryreforderbychild), [&lt;dbEntryRef&gt;.OrderByKey](realtime#dbentryreforderbykey) and [&lt;dbEntryRef&gt;.OrderByValue](realtime#dbentryreforderbyvalue)). The filter assures that the returned results start at a specific value.

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.StartAt(value)
> ```

|Argument|Type|Description|
|----|----|----|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to start the query at.|

<br>

 <br>

<br>

**Returns:**

> [dbEntryRef](realtime#dbentryref)

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("players/healthList").OrderByValue().StartAt(10).Read();
```
The code above performs a read operation (using the [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) method) on the database reference `"players/healthList"` (using the [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath) method) ordered by the value (using the [&lt;dbEntryRef&gt;.OrderByValue](realtime#dbentryreforderbyvalue) method), returning only those values that are above or equal to `10`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.EndAt

This function is a filter that should be used when performing a [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) operation or creating [&lt;dbEntryRef&gt;.Listener](realtime#dbentryreflistener) that is ordered in some way (see [&lt;dbEntryRef&gt;.OrderByChild](realtime#dbentryreforderbychild), [&lt;dbEntryRef&gt;.OrderByKey](realtime#dbentryreforderbykey) and [&lt;dbEntryRef&gt;.OrderByValue](realtime#dbentryreforderbyvalue)). The filter assures that the returned results stop at a specific value.

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.EndAt(value)
> ```

|Argument|Type|Description|
|----|----|----|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to stop the query at.|

<br>

 <br>

<br>

**Returns:**

> [dbEntryRef](realtime#dbentryref)

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("players/healthList").OrderByValue().EndAt(99).Read();
```
The code above performs a read operation (using the [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) method) on the database reference `"players/healthList"` (using the [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath) method) ordered by the value (using the [&lt;dbEntryRef&gt;.OrderByValue](realtime#dbentryreforderbyvalue) method), returning only values below or equal to `99`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.LimitToLast

This function is a filter that should be used when performing a [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) operation or creating [&lt;dbEntryRef&gt;.Listener](realtime#dbentryreflistener) that is ordered in some way (see [&lt;dbEntryRef&gt;.OrderByChild](realtime#dbentryreforderbychild), [&lt;dbEntryRef&gt;.OrderByKey](realtime#dbentryreforderbykey) and [&lt;dbEntryRef&gt;.OrderByValue](realtime#dbentryreforderbyvalue)). The filter assures that the returned results are the last `amount` of elements.

> [!NOTE]
>
>  This method will filter elements from the end of the ordered group; if you want to read from the start, use [&lt;dbEntryRef&gt;.LimitToFirst](realtime#dbentryreflimittofirst) instead.

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.LimitToLast(amount)
> ```

|Argument|Type|Description|
|----|----|----|
|amount|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of results to read (from the end)|

<br>

 <br>

<br>

**Returns:**

> [dbEntryRef](realtime#dbentryref)

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("players/healthList").OrderByValue().LimitToLast(5).Read();
```
The code above performs a read operation (using the [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) method) on the database reference `"players/healthList"` (using the [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath) method) ordered by the value (using the [&lt;dbEntryRef&gt;.OrderByValue](realtime#dbentryreforderbyvalue) method), returning only the last `5` results.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.OrderByKey

This method should be used when performing a [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) operation or creating a [&lt;dbEntryRef&gt;.Listener](realtime#dbentryreflistener), and orders the returned results by key so they can be then filtered using one of the filtering methods (see [&lt;dbEntryRef&gt;.StartAt](realtime#dbentryrefstartat), [&lt;dbEntryRef&gt;.EndAt](realtime#dbentryrefendat), [&lt;dbEntryRef&gt;.EqualTo](realtime#dbentryrefequalto), [&lt;dbEntryRef&gt;.LimitToFirst](realtime#dbentryreflimittofirst) and[&lt;dbEntryRef&gt;.LimitToLast](realtime#dbentryreflimittolast)).

> [!NOTE]
>
>  The final result from the `Read()` call will not be sorted; the sort order is only used by any filter methods chained after this.

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.OrderByKey()
> ```

<br>

 <br>

<br>

**Returns:**

> [dbEntryRef](realtime#dbentryref)

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("enemies/names").OrderByKey().LimitToFirst(5).Read();
```
The code above performs a read operation (using the [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) method) on the database reference `"enemies/names"` (using the [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath) method) ordering the results by key and returning only the first `5` elements (using the [&lt;dbEntryRef&gt;.LimitToFirst](realtime#dbentryreflimittofirst) method).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbEntryRef&gt;.OrderByValue

This method should be used when performing a [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) operation or creating a [&lt;dbEntryRef&gt;.Listener](realtime#dbentryreflistener), and orders the returned results by value so they can be then filtered using one of the filtering methods (see [&lt;dbEntryRef&gt;.StartAt](realtime#dbentryrefstartat), [&lt;dbEntryRef&gt;.EndAt](realtime#dbentryrefendat), [&lt;dbEntryRef&gt;.EqualTo](realtime#dbentryrefequalto), [&lt;dbEntryRef&gt;.LimitToFirst](realtime#dbentryreflimittofirst) and[&lt;dbEntryRef&gt;.LimitToLast](realtime#dbentryreflimittolast)).

> [!NOTE]
>
>  The final result from the `Read()` call will not be sorted; the sort order is only used by any filter methods chained after this.

<br>

**Syntax:**

> ```gml
> <dbEntryRef>.OrderByValue()
> ```

<br>

 <br>

<br>

**Returns:**

> [dbEntryRef](realtime#dbentryref)

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("enemies/names").OrderByValue().LimitToFirst(5).Read();
```
The code above performs a read operation (using the [&lt;dbEntryRef&gt;.Read](realtime#dbentryrefread) method) on the database reference `"enemies/names"` (using the [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath) method) ordering the results by value and returning only the first `5` elements (using the [&lt;dbEntryRef&gt;.LimitToFirst](realtime#dbentryreflimittofirst) method).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# dbEntryRef

This struct is referenced by the following functions:

* [FirebaseRealTime](realtime#firebaserealtime)
* [&lt;dbEntryRef&gt;.Path](realtime#dbentryrefpath)
* [&lt;dbEntryRef&gt;.Child](realtime#dbentryrefchild)
* [&lt;dbEntryRef&gt;.Parent](realtime#dbentryrefparent)
* [&lt;dbEntryRef&gt;.Push](realtime#dbentryrefpush)
* [&lt;dbEntryRef&gt;.LimitToFirst](realtime#dbentryreflimittofirst)
* [&lt;dbEntryRef&gt;.OrderByChild](realtime#dbentryreforderbychild)
* [&lt;dbEntryRef&gt;.EqualTo](realtime#dbentryrefequalto)
* [&lt;dbEntryRef&gt;.StartAt](realtime#dbentryrefstartat)
* [&lt;dbEntryRef&gt;.EndAt](realtime#dbentryrefendat)
* [&lt;dbEntryRef&gt;.LimitToLast](realtime#dbentryreflimittolast)
* [&lt;dbEntryRef&gt;.OrderByKey](realtime#dbentryreforderbykey)
* [&lt;dbEntryRef&gt;.OrderByValue](realtime#dbentryreforderbyvalue)

<br>

<br>
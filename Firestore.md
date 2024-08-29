<a id="top"></a>

# **Firestore**

![](assets/firestoreBanner.png)

Cloud Firestore is a flexible, scalable database for mobile, web, and server development from Firebase and Google Cloud. Like Firebase Realtime Database, it keeps your data in sync across client apps through real-time listeners and offers offline support for mobile and web so you can build responsive apps that work regardless of network latency or Internet connectivity. Cloud Firestore also offers seamless integration with other Firebase and Google Cloud products, including Cloud Functions.
Check the [official page](https://firebase.google.com/docs/firestore) for more information.

## Setup

Before starting to use any Firebase extensions, you are required to follow some initial configuration steps.

> [!NOTE]
>
>  The **SDK** version is only available for the Android, iOS and Web targets; if you're targeting other devices please follow the steps for **REST API**.

* [Create Project](guides_analytics#Create_Project) (skip this if you already have a project)
* [Firebase Console](guides_firestore#Firebase_Console) (enabling Firebase Firestore)
* [Platform Setup](guides_firestore#Platform_Setup) (configuring SDKs or REST API)

## Functions

The Firestore extension was implemented using a fluent-API (method chaining) approach and the entry point for interacting with the database is using the function [FirebaseFirestore](firestore#firebasefirestore), which will return a [dbReference](firestore#dbreference), that can be either a *&lt;dbCollection&gt;* or a *&lt;dbDocument&gt;*.

> [!NOTE]
>
>  The write functions [&lt;dbReference&gt;.Set](firestore#dbreferenceset) and [&lt;dbReference&gt;.Update](firestore#dbreferenceupdate) can take a struct, an array or a JSON encoded string.

The following functions are given for working with the Firebase Firestore extension:

* [FirebaseFirestore](firestore#firebasefirestore)
* [&lt;dbReference&gt;.Child](firestore#dbreferencechild)
* [&lt;dbReference&gt;.Delete](firestore#dbreferencedelete)
* [&lt;dbReference&gt;.Listener](firestore#dbreferencelistener)
* [&lt;dbReference&gt;.ListenerRemove](firestore#dbreferencelistenerremove)
* [&lt;dbReference&gt;.ListenerRemoveAll](firestore#dbreferencelistenerremoveall)
* [&lt;dbReference&gt;.Parent](firestore#dbreferenceparent)
* [&lt;dbReference&gt;.Read](firestore#dbreferenceread)
* [&lt;dbReference&gt;.Set](firestore#dbreferenceset)
* [&lt;dbReference&gt;.Update](firestore#dbreferenceupdate)
* [&lt;dbReference&gt;.Query](firestore#dbreferencequery)

## Filter Functions

The functions given below should only be used for filtering data when querying the database using the [&lt;dbReference&gt;.Query](firestore#dbreferencequery) function given above.

* [&lt;dbReference&gt;.EndAt](firestore#dbreferenceendat)
* [&lt;dbReference&gt;.Limit](firestore#dbreferencelimit)
* [&lt;dbReference&gt;.OrderBy](firestore#dbreferenceorderby)
* [&lt;dbReference&gt;.StartAt](firestore#dbreferencestartat)
* [&lt;dbReference&gt;.Where](firestore#dbreferencewhere)
* [&lt;dbReference&gt;.WhereEqual](firestore#dbreferencewhereequal)
* [&lt;dbReference&gt;.WhereGreaterThan](firestore#dbreferencewheregreaterthan)
* [&lt;dbReference&gt;.WhereGreaterThanOrEqual](firestore#dbreferencewheregreaterthanorequal)
* [&lt;dbReference&gt;.WhereLessThan](firestore#dbreferencewherelessthan)
* [&lt;dbReference&gt;.WhereLessThanOrEqual](firestore#dbreferencewherelessthanorequal)
* [&lt;dbReference&gt;.WhereNotEqual](firestore#dbreferencewherenotequal)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [dbReference](firestore#dbreference)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.Child

The method appends the given relative path to the current path of a [dbReference](firestore#dbreference).

<br>

**Syntax:**

> ```gml
> <dbReference>.Child(path)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The relative child path.|

<br>

 <br>

<br>

**Returns:**

> [dbReference](firestore#dbreference)

<br>

**Example:**

```gml
var _rootPath = "database";
var _dbReference = FirebaseFirestore(_rootPath).Child("players/hero");
```
  The code sample above will create a &lt;dbReference&gt; to the `"database"` path and afterwards appends the relative path `"player/hero"` to it, meaning the resulting reference (`dbReference`) now points to the `"database/player/hero"` path.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.Delete

This method deletes the current document reference and returns a listener identifier.

> [!WARNING]
>
>  This function will only work on dbDocuments; if you pass in a dbCollection it won't be deleted.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> <dbReference>.Delete()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseFirestore_Document_Delete"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|path|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The path of the database reference.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection/oldDoc").Delete();
```
In the code above we first get the reference to a database path (`"myCollection/oldDoc"`) and then delete that entry. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "FirebaseFirestore_Document_Delete")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Document was deleted successfully.");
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

# FirebaseFirestore

This function is the entry point for database interactions using the Firebase Firestore extension.  It returns a [dbReference](firestore#dbreference) that can further be modified and configured using chained methods.

> [!NOTE]
>
>  Firebase Firestore implements a fluent-API meaning almost all functions return **self** allowing them to be chained and for you to build complex database interactions while keeping the code clean and easy to follow. Entries in the database are structs and are referred as *&lt; **dbReference* &gt;** in this documentation (they can be either a &lt;dbDocument&gt; or a &lt;dbCollection&gt; depending on the path). These, under the hood, are structs that point to a specific path in the database (they are NOT the actual entry).

<br>

**Syntax:**

> ```gml
> FirebaseFirestore(path=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path reference to document or collection|

<br>

 <br>

<br>

**Returns:**

> [dbReference](firestore#dbreference)

<br>

**Example:**

```gml
var _data = { name: "Hero", level: 99 };
var _json = json_stringify(_data);
FirebaseFirestore("playersCollection/heroDocument").Set(_json);
```
The code sample above will create a data structure (`_data`) that will be stored inside the database. This data needs to be converted to string using the [json_stringify](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_stringify.htm) function. Afterwards it creates a &lt;dbReference&gt; to the path `"playersCollection/heroDocument"` and calls the [&lt;dbReference&gt;.Set](firestore#dbreferenceset) method on it (setting the database path to the specified value).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.Listener

The method listens for changes to a given document in the database. If you need to stop listening to changes you can use [&lt;dbReference&gt;.ListenerRemove](firestore#dbreferencelistenerremove) for a specific database reference or [&lt;dbReference&gt;.ListenerRemoveAll](firestore#dbreferencelistenerremoveall) to remove all listeners.

> [!WARNING]
>
>  When you no longer need to listen to changes make sure to remove the listeners; not doing so can lead to memory leaks.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> <dbReference>.Listener()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseFirestore_Document_Listener"` or `"FirebaseFirestore_Collection_Listener"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path of the database reference.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string of either a **struct** (document) or **array** (collection)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection/newDoc").Listener();
```
The code above starts listening for updates on the document (`"myCollection/newDoc"`). If this reference gets updated, set or deleted an Async event will be triggered. The function call will return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "FirebaseFirestore_Document_Listener")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Changes were made to this document");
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

# &lt;dbReference&gt;.ListenerRemove

This function removes a previously created listener (that was created using the function [&lt;dbReference&gt;.Listener](firestore#dbreferencelistener)).

> [!TIP]
>
>  If you wish to remove all created listeners use the function [&lt;dbReference&gt;.ListenerRemoveAll](firestore#dbreferencelistenerremoveall) instead.

<br>

**Syntax:**

> ```gml
> <dbReference>.ListenerRemove(listenerId)
> ```

|Argument|Type|Description|
|----|----|----|
|listenerId|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The listener ID to be removed.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection/myDoc").Listener();

// Some time later
FirebaseFirestore().ListenerRemove(listenerId);
```
The code sample above starts by creating a listener to a database reference path (using the [&lt;dbReference&gt;.Listener](firestore#dbreferencelistener) function) which returns a listener ID (`listenerId`); at a later stage it removes that listener.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.ListenerRemoveAll

This function removes all previously created listeners (that were created using the function [&lt;dbReference&gt;.Listener](firestore#dbreferencelistener)).

> [!TIP]
>
>  If you wish to remove a specific listener use the function [&lt;dbReference&gt;.ListenerRemove](firestore#dbreferencelistenerremove) instead.

<br>

**Syntax:**

> ```gml
> <dbReference>.ListenerRemoveAll()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
listenerId1 = FirebaseFirestore("myCollection/myDoc").Listener();
listenerId2 = FirebaseFirestore("myCollection/otherDoc").Listener();
listenerId3 = FirebaseFirestore("myCollection").Listener();

// Some time later
FirebaseFirestore().ListenerRemoveAll();
```
The code above creates three listeners (using the [&lt;dbReference&gt;.Listener](firestore#dbreferencelistener) function) and after some time it removes them all.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.Parent

This method goes up the hierarchy to the parent path of the current &lt;dbReference&gt; struct.

<br>

**Syntax:**

> ```gml
> <dbReference>.Parent()
> ```

<br>

 <br>

<br>

**Returns:**

> [dbReference](firestore#dbreference)

<br>

**Example:**

```gml
var _dbPath = "database/player/hero";
var _dbReference = FirebaseFirestore(_dbPath).Parent();
```
The code above creates a &lt;dbReference&gt; to the `"database/player/hero"` path and afterwards goes up to the parent path meaning the resulting reference (`_dbReference`) now points to the `"database/player"` path.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.Read

This method reads the current database reference and returns a listener identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> <dbReference>.Read()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseFirestore_Document_Read"` or `"FirebaseFirestore_Collection_Read"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path of the database reference.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string of either a **struct** (document) or **array** (collection)|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection/myDoc").Read();
```
The code above first gets the reference to a database document (`"myCollection/oldDoc"`) and then reads that entry. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "FirebaseFirestore_Document_Read")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Document data is: " + async_load[? "value"]);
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

# &lt;dbReference&gt;.Set

This method creates or overwrites a document on the database. If &lt;dbReference&gt; is a collection then a document will be automatically created with an auto-generated name. If you wish to update an existing document instead of replacing it use [&lt;dbReference&gt;.Update](firestore#dbreferenceupdate) instead. This function returns a listener identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> <dbReference>.Set(json)
> ```

|Argument|Type|Description|
|----|----|----|
|json|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) or [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm) or [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|A struct, array or JSON formatted string to fill the document with.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseFirestore_Document_Set"` or `"FirebaseFirestore_Collection_Add"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path of the database reference.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
var _data = { name: "Hero", level: 100 };
var _json = json_stringify(_data);
listenerId = FirebaseFirestore("myCollection/newDoc").Set(_json);
// OR:
// listenerId = FirebaseFirestore("myCollection/newDoc").Set(_data);
```
The code above creates a JSON formatted string of a struct using the [json_stringify](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_stringify.htm) function (or directly from the struct as shown in the comments) and then sets the database document (`"myCollection/newDoc"`) to the new string. The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if (async_load[? "type"] == "FirebaseFirestore_Document_Set")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Set() function call succeeded!");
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

# &lt;dbReference&gt;.Update

This method updates the given document on the database, without deleting any omitted keys. This function returns a listener identifier.

> [!NOTE]
>
>  This function will only work on dbDocuments; if you pass in a dbCollection it won't be updated.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> <dbReference>.Update(json)
> ```

|Argument|Type|Description|
|----|----|----|
|json|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) or [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm) or [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|A struct, array or JSON formatted string to fill the document with.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseFirestore_Document_Update"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path of the database reference.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
var _data = { level: 200 };
var _json = json_stringify(_data);
listenerId = FirebaseFirestore("myCollection/newDoc").Update(_json);
// OR:
// listenerId = FirebaseFirestore("myCollection/newDoc").Update(_data);
```
The code above creates a JSON formatted string of a struct using the [json_stringify](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_stringify.htm) function (or directly from the struct as shown in the comments) and then updates the document (`"myCollection/newDoc"`) with the new key/value pairs (omitted keys will not be deleted). The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "FirebaseFirestore_Document_Update")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(".Update() function call succeeded!");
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

# &lt;dbReference&gt;.EndAt

This method is a filter that should be used when performing a [&lt;dbReference&gt;.Query](firestore#dbreferencequery) that is ordered by a specific field. The filter assures that the queried documents stop at a specific value (relative to the field specified in [&lt;dbReference&gt;.OrderBy](firestore#dbreferenceorderby)).

<br>

**Syntax:**

> ```gml
> <dbReference>.EndAt(value)
> ```

|Argument|Type|Description|
|----|----|----|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to stop the query at.|

<br>

 <br>

<br>

**Returns:**

> [dbReference](firestore#dbreference)

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").OrderBy("Points", "ASCENDING").EndAt(99).Query();
```
The code above performs a query (using the [&lt;dbReference&gt;.Query](firestore#dbreferencequery) function) on the database reference `"myCollection"` ordered by the `"Points"` field in an ascending order (using the [&lt;dbReference&gt;.OrderBy](firestore#dbreferenceorderby) function) ending the query results when the `"Points"` reach the value `99`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.Limit

This method is a filter that should be used when performing a [&lt;dbReference&gt;.Query](firestore#dbreferencequery) that will limit the number of queried documents.

<br>

**Syntax:**

> ```gml
> <dbReference>.Limit(value)
> ```

|Argument|Type|Description|
|----|----|----|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of documents to return.|

<br>

 <br>

<br>

**Returns:**

> [dbReference](firestore#dbreference)

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").OrderBy("Points", "ASCENDING").Limit(10).Query();
```
The code above performs a query (using the [&lt;dbReference&gt;.Query](firestore#dbreferencequery) function) on the database reference `"myCollection"` ordered by the `"Points"` field in an ascending order (using the [&lt;dbReference&gt;.OrderBy](firestore#dbreferenceorderby) function) and returns the first `10` elements.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.OrderBy

This method is a filter that should be used when performing a [&lt;dbReference&gt;.Query](firestore#dbreferencequery) that will return documents ordered by a specific field.

> [!NOTE]
>
>  This function does not ensure that the data you receive from your query will be sorted, however any other filter functions being called after this will see the data sorted in the correct order. For example, if you call this function to sort a collection in an **ascending order** and then call `.Limit(5)`, you will get the first 5 items from that **sorted list** however those 5 items may not get to you in the same order.

<br>

**Syntax:**

> ```gml
> <dbReference>.OrderBy(path, direction)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the field to be used for sorting/ordering|
|direction|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The direction to order by `"ASCENDING"` or `"DESCENDING"`|

<br>

 <br>

<br>

**Returns:**

> [dbReference](firestore#dbreference)

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").OrderBy("Points", "ASCENDING").Limit(10).Query();
```
The code above performs a query (using the [&lt;dbReference&gt;.Query](firestore#dbreferencequery) function) on the database reference `"myCollection"` ordered by the `"Points"` field in an ascending order and returns the first `10` elements (using the [&lt;dbReference&gt;.Limit](firestore#dbreferencelimit) function).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.Query

This method executes a query and returns a listener identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> <dbReference>.Query()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"FirebaseFirestore_Collection_Query"`|
|listener|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path of the database reference.|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON formatted string of an **array**|
|errorMessage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The readable error message|

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").OrderBy("Points", "ASCENDING").Limit(10).Query();
```
The code above performs a query (using the [&lt;dbReference&gt;.Query](firestore#dbreferencequery) function) on the database reference `"myCollection"` ordered by the `"Points"` field in an ascending order and returns the first `10` elements (using the [&lt;dbReference&gt;.Limit](firestore#dbreferencelimit) function). The function call will then return a listener ID (`listenerId`) that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "FirebaseFirestore_Collection_Query")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(async_load[? "value"]);
    }
    else
    {
        var _errorMessage = async_load[? "errorMessage"];
    }
}
```
The code above matches the response against the correct event **type** and logs the results of the performed query.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.StartAt

This method is a filter that should be used when performing a [&lt;dbReference&gt;.Query](firestore#dbreferencequery) that is ordered by a specific field. The filter assures that the queried documents start at a specific value (relative to the field specified in [&lt;dbReference&gt;.OrderBy](firestore#dbreferenceorderby)).

<br>

**Syntax:**

> ```gml
> <dbReference>.StartAt(value)
> ```

|Argument|Type|Description|
|----|----|----|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to start the query at.|

<br>

 <br>

<br>

**Returns:**

> [dbReference](firestore#dbreference)

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").OrderBy("Points", "ASCENDING").StartAt(10).Query();
```
The code above performs a query (using the [&lt;dbReference&gt;.Query](firestore#dbreferencequery) function) on the database reference `"myCollection"` ordered by the `"Points"` field in an ascending order (using the [&lt;dbReference&gt;.OrderBy](firestore#dbreferenceorderby) function) starting the query results when the `"Points"` fields is higher then `10`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.Where

This method is a filter that should be used when performing a [&lt;dbReference&gt;.Query](firestore#dbreferencequery) and allows you to perform comparison operations on a field's values.

<br>

**Syntax:**

> ```gml
> <dbReference>.Where(path, operation, value)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to field.|
|operation|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Any one of the following operations (as strings): `"=="`,`"!="`,`""`,`">"`,`">="`,`"="`|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value used for the comparison.|

<br>

 <br>

<br>

**Returns:**

> [dbReference](firestore#dbreference)

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").Where("Points", ">=", 1000).Query();
```
The code above performs a query (using the [&lt;dbReference&gt;.Query](firestore#dbreferencequery) function) on the database reference `"myCollection"` returning every element where the `"Points"` field is more than or equal to `1000`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.WhereEqual

This method is a filter that can be used when performing a [&lt;dbReference&gt;.Query](firestore#dbreferencequery) and selects elements where the field's `path` value is equal to `value`.

<br>

**Syntax:**

> ```gml
> <dbReference>.WhereEqual(path, value)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to field.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value used for the comparison.|

<br>

 <br>

<br>

**Returns:**

> [dbReference](firestore#dbreference)

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").WhereEqual("Points", 1000).Query();
```
The code above performs a query (using the [&lt;dbReference&gt;.Query](firestore#dbreferencequery) function) on the database reference `"myCollection"` returning every element where the `"Points"` field is equal to `1000`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.WhereGreaterThan

This method is a filter that can be used when performing a [&lt;dbReference&gt;.Query](firestore#dbreferencequery) and selects elements where the field's `path` value is greater than `value`.

<br>

**Syntax:**

> ```gml
> <dbReference>.WhereGreaterThan(path, value)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to field.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value used for the comparison.|

<br>

 <br>

<br>

**Returns:**

> [dbReference](firestore#dbreference)

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").WhereGreaterThan("Points", 1000).Query();
```
The code above performs a query (using the [&lt;dbReference&gt;.Query](firestore#dbreferencequery) function) on the database reference `"myCollection"` returning every element where the `"Points"` field is greater than `1000`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.WhereGreaterThanOrEqual

This method is a filter that can be used when performing a [&lt;dbReference&gt;.Query](firestore#dbreferencequery) and selects elements where the field's `path` value is greater than or equal to `value`.

<br>

**Syntax:**

> ```gml
> <dbReference>.WhereGreaterThanOrEqual(path, value)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to field.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value used for the comparison.|

<br>

 <br>

<br>

**Returns:**

> [dbReference](firestore#dbreference)

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").WhereGreaterThanOrEqual("Points", 1000).Query();
```
The code above performs a query (using the [&lt;dbReference&gt;.Query](firestore#dbreferencequery) function) on the database reference `"myCollection"` returning every element where the `"Points"` field is greater than or equal to `1000`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.WhereLessThan

This method is a filter that can be used when performing a [&lt;dbReference&gt;.Query](firestore#dbreferencequery) and selects elements where the field's `path` value is less than `value`.

<br>

**Syntax:**

> ```gml
> <dbReference>.WhereLessThan(path, value)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to field.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value used for the comparison.|

<br>

 <br>

<br>

**Returns:**

> [dbReference](firestore#dbreference)

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").WhereLessThan("Points", 1000).Query();
```
The code above performs a query (using the [&lt;dbReference&gt;.Query](firestore#dbreferencequery) function) on the database reference `"myCollection"` returning every element where the `"Points"` field is less than `1000`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.WhereLessThanOrEqual

This method is a filter that can be used when performing a [&lt;dbReference&gt;.Query](firestore#dbreferencequery) and selects elements where the field's `path` value is less than or equal to `value`.

<br>

**Syntax:**

> ```gml
> <dbReference>.WhereLessThanOrEqual(path, value)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to field.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value used for the comparison.|

<br>

 <br>

<br>

**Returns:**

> [dbReference](firestore#dbreference)

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").WhereLessThanOrEqual("Points", 1000).Query();
```
The code above performs a query (using the [&lt;dbReference&gt;.Query](firestore#dbreferencequery) function) on the database reference `"myCollection"` returning every element where the `"Points"` field is less than or equal to `1000`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# &lt;dbReference&gt;.WhereNotEqual

This method is a filter that can be used when performing a [&lt;dbReference&gt;.Query](firestore#dbreferencequery) and selects elements where the field's `path` value is not equal to `value`.

<br>

**Syntax:**

> ```gml
> <dbReference>.WhereNotEqual(path, value)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to field.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value used for the comparison.|

<br>

 <br>

<br>

**Returns:**

> [dbReference](firestore#dbreference)

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").WhereNotEqual("Points", 1000).Query();
```
The code above performs a query (using the [&lt;dbReference&gt;.Query](firestore#dbreferencequery) function) on the database reference `"myCollection"` returning every element where the `"Points"` field is not equal to `1000`.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# dbReference

This struct is used by the Firestore functions. You use methods on it to build and refine the query.

See the examples included with the various functions.

This struct is referenced by the following functions:

* [&lt;dbReference&gt;.Child](firestore#dbreferencechild)
* [FirebaseFirestore](firestore#firebasefirestore)
* [&lt;dbReference&gt;.Parent](firestore#dbreferenceparent)
* [&lt;dbReference&gt;.EndAt](firestore#dbreferenceendat)
* [&lt;dbReference&gt;.Limit](firestore#dbreferencelimit)
* [&lt;dbReference&gt;.OrderBy](firestore#dbreferenceorderby)
* [&lt;dbReference&gt;.StartAt](firestore#dbreferencestartat)
* [&lt;dbReference&gt;.Where](firestore#dbreferencewhere)
* [&lt;dbReference&gt;.WhereEqual](firestore#dbreferencewhereequal)
* [&lt;dbReference&gt;.WhereGreaterThan](firestore#dbreferencewheregreaterthan)
* [&lt;dbReference&gt;.WhereGreaterThanOrEqual](firestore#dbreferencewheregreaterthanorequal)
* [&lt;dbReference&gt;.WhereLessThan](firestore#dbreferencewherelessthan)
* [&lt;dbReference&gt;.WhereLessThanOrEqual](firestore#dbreferencewherelessthanorequal)
* [&lt;dbReference&gt;.WhereNotEqual](firestore#dbreferencewherenotequal)

<br>

<br>
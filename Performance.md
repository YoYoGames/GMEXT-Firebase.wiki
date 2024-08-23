<a id="top"></a>

# **Performance Monitoring**

![](assets/overviewPerformanceMonitoring.png)

Firebase Performance Monitoring is a service that helps you to gain insight into the performance characteristics of your Apple, Android, and web apps.
You use the Performance Monitoring SDK to collect performance data from your app, then review and analyze that data in the Firebase console. Performance Monitoring helps you to understand in real time where the performance of your app can be improved so that you can use that information to fix performance issues.

## General Functions

These functions are provided for general interaction with the extension:

* [FirebasePerformance_isPerformanceCollectionEnabled](performance#firebaseperformance_isperformancecollectionenabled)
* [FirebasePerformance_setPerformanceCollectionEnabled](performance#firebaseperformance_setperformancecollectionenabled)

## HTTP Metric Functions

Metric is used to collect data for network requests/responses. A new object must be used for every request/response.

* [FirebasePerformance_HttpMetric_Attribute_Get](performance#firebaseperformance_httpmetric_attribute_get)
* [FirebasePerformance_HttpMetric_Attribute_GetAll](performance#firebaseperformance_httpmetric_attribute_getall)
* [FirebasePerformance_HttpMetric_Attribute_Put](performance#firebaseperformance_httpmetric_attribute_put)
* [FirebasePerformance_HttpMetric_Attribute_Remove](performance#firebaseperformance_httpmetric_attribute_remove)
* [FirebasePerformance_HttpMetric_Create](performance#firebaseperformance_httpmetric_create)
* [FirebasePerformance_HttpMetric_SetHttpResponseCode](performance#firebaseperformance_httpmetric_sethttpresponsecode)
* [FirebasePerformance_HttpMetric_SetRequestPayloadSize](performance#firebaseperformance_httpmetric_setrequestpayloadsize)
* [FirebasePerformance_HttpMetric_SetResponseContentType](performance#firebaseperformance_httpmetric_setresponsecontenttype)
* [FirebasePerformance_HttpMetric_SetResponsePayloadSize](performance#firebaseperformance_httpmetric_setresponsepayloadsize)
* [FirebasePerformance_HttpMetric_Start](performance#firebaseperformance_httpmetric_start)
* [FirebasePerformance_HttpMetric_Stop](performance#firebaseperformance_httpmetric_stop)

## Trace Functions

Trace allows you to set beginning and end of a certain action in your app. This will allow you to measure performance of tasks.

* [FirebasePerformance_Trace_Attribute_GetAll](performance#firebaseperformance_trace_attribute_getall)
* [FirebasePerformance_Trace_Attribute_Put](performance#firebaseperformance_trace_attribute_put)
* [FirebasePerformance_Trace_Attribute_Remove](performance#firebaseperformance_trace_attribute_remove)
* [FirebasePerformance_Trace_Create](performance#firebaseperformance_trace_create)
* [FirebasePerformance_Trace_Metric_GetLong](performance#firebaseperformance_trace_metric_getlong)
* [FirebasePerformance_Trace_Metric_Increment](performance#firebaseperformance_trace_metric_increment)
* [FirebasePerformance_Trace_Metric_Put](performance#firebaseperformance_trace_metric_put)
* [FirebasePerformance_Trace_Start](performance#firebaseperformance_trace_start)
* [FirebasePerformance_Trace_Stop](performance#firebaseperformance_trace_stop)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_isPerformanceCollectionEnabled

This function returns whether performance monitoring is enabled or disabled. This respects the Firebase Performance specific values first, and if these aren't set, uses the Firebase wide data collection switch.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_isPerformanceCollectionEnabled()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
FirebasePerformance_setPerformanceCollectionEnabled(!FirebasePerformance_isPerformanceCollectionEnabled());
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_setPerformanceCollectionEnabled

This function enables or disables performance monitoring. This setting is persisted and applied on future invocations of your application. By default, performance monitoring is enabled.

To disable performance monitoring before of start the app in the extension injection change `firebase_performance_collection_enabled` to false.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_setPerformanceCollectionEnabled(enabled)
> ```

|Argument|Type|Description|
|----|----|----|
|enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Should performance monitoring be enabled|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_setPerformanceCollectionEnabled(!FirebasePerformance_isPerformanceCollectionEnabled());
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_HttpMetric_Attribute_Get

This function returns the value of an attribute.

> [!NOTE]
>
>  this function is only available in Android.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_HttpMetric_Attribute_Get(name, attribute)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|HttpMetric name|
|attribute|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Attribute name|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"gamemaker.io","GET");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2");
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric));
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html")//, application/json, etc...
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200);
FirebasePerformance_HttpMetric_Start(httpMetric);

//After some time
FirebasePerformance_HttpMetric_Stop(httpMetric);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_HttpMetric_Attribute_GetAll

This function returns all attributes in JSON format.

> [!NOTE]
>
>  This function is only available in Android.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_HttpMetric_Attribute_GetAll(name, attribute)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|HttpMetric name|
|attribute|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Attribute name|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"gamemaker.io","GET");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2");
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric));
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html");//, application/json, etc...
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200);
FirebasePerformance_HttpMetric_Start(httpMetric);

//After some time
FirebasePerformance_HttpMetric_Stop(httpMetric);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_HttpMetric_Attribute_Put

This function sets a String value for the specified attribute. Updates the value of the attribute if the attribute already exists.

> [!NOTE]
>
>  This function is only available in Android.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_HttpMetric_Attribute_Put(name, attribute, value)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|HttpMetric name|
|attribute|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Attribute name|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Value of the attribute|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"gamemaker.io","GET");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2");
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric));
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html");//, application/json, etc.
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200);
FirebasePerformance_HttpMetric_Start(httpMetric);

//After some time
FirebasePerformance_HttpMetric_Stop(httpMetric);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_HttpMetric_Attribute_Remove

This function removes an already added attribute from the HttpMetric.

> [!NOTE]
>
>  This function is only available in Android.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_HttpMetric_Attribute_Remove(name, attribute)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|HttpMetric name|
|attribute|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Attribute name|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"gamemaker.io","GET");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2");
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric));
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html");//, application/json, etc.
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200);
FirebasePerformance_HttpMetric_Start(httpMetric);

//After some time
FirebasePerformance_HttpMetric_Stop(httpMetric);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_HttpMetric_Create

This function creates a HttpMetric object for collecting network performance data for one request/response.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_HttpMetric_Create(name, url, method)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|HttpMetric name|
|url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|a valid url String, cannot be empty|
|method|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|One of the values GET, PUT, POST, DELETE, HEAD, PATCH, OPTIONS, TRACE, or CONNECT|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"gamemaker.io","GET");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2");
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric));
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html");//, application/json, etc.
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200);
FirebasePerformance_HttpMetric_Start(httpMetric);

//After some time
FirebasePerformance_HttpMetric_Stop(httpMetric);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_HttpMetric_SetHttpResponseCode

This function sets the HTTP response code of the request.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_HttpMetric_SetHttpResponseCode(name, responseCode)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|HttpMetric name|
|responseCode|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|valid values are greater than 0|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"gamemaker.io","GET");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2");
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric));
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html");//, application/json, etc.
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200);
FirebasePerformance_HttpMetric_Start(httpMetric);

//After some time
FirebasePerformance_HttpMetric_Stop(httpMetric);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_HttpMetric_SetRequestPayloadSize

This function sets the size of the request payload.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_HttpMetric_SetRequestPayloadSize(arg)
> ```

|Argument|Type|Description|
|----|----|----|
|arg|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The argument to be passed in|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"gamemaker.io","GET");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2");
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric));
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html");//, application/json, etc.
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200);
FirebasePerformance_HttpMetric_Start(httpMetric);

//After some time
FirebasePerformance_HttpMetric_Stop(httpMetric);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_HttpMetric_SetResponseContentType

This function sets the content type of the response such as text/html, application/json, etc.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_HttpMetric_SetResponseContentType(name, contentType)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|HttpMetric Name|
|contentType|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|valid string of MIME type. Invalid usage will be logged.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"gamemaker.io","GET");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2");
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric));
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html");//, application/json, etc.
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200);
FirebasePerformance_HttpMetric_Start(httpMetric);

//After some time
FirebasePerformance_HttpMetric_Stop(httpMetric);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_HttpMetric_SetResponsePayloadSize

This function sets the size of the response payload.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_HttpMetric_SetResponsePayloadSize(name, bytes)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|HttpMetric name|
|bytes|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Valid values are greater than or equal to 0. Invalid usage will be logged.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"gamemaker.io","GET");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2");
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric));
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html");//, application/json, etc.
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200);
FirebasePerformance_HttpMetric_Start(httpMetric);

//After some time
FirebasePerformance_HttpMetric_Stop(httpMetric);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_HttpMetric_Start

This function marks the start time of the request.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_HttpMetric_Start(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|HttpMetric name|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"gamemaker.io","GET")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2");
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric));
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html");//, application/json, etc.
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200);
FirebasePerformance_HttpMetric_Start(httpMetric);

//After some time
FirebasePerformance_HttpMetric_Stop(httpMetric);

```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_HttpMetric_Stop

This function marks the end time of the response and queues the network request metric on the device for transmission. Check logcat for transmission info.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_HttpMetric_Stop(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|HttpMetric name|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"gamemaker.io","GET");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1");
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2");
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric));
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html");//, application/json, etc.
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100);
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200);
FirebasePerformance_HttpMetric_Start(httpMetric);

//After some time
FirebasePerformance_HttpMetric_Stop(httpMetric);
```
 The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_Trace_Attribute_GetAll

This function returns the map of all the attributes added to this trace.

> [!NOTE]
>
>  This function is only available in Android.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_Trace_Attribute_GetAll(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Trace name|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName);
FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1");
FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2");
show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"));
show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName));
FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10);
FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1);
show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"));
FirebasePerformance_Trace_Start(TraceName);

//After some time...
FirebasePerformance_Trace_Stop(TraceName);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_Trace_Attribute_Put

This function sets a String value for the specified attribute.

> [!NOTE]
>
>  This function is only available in Android.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_Trace_Attribute_Put(name, attribute, value)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Trace name|
|attribute|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Attribute name|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Value of the attribute|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName);
FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1");
FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2");
show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"));
show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName));
FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10);
FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1);
show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"));
FirebasePerformance_Trace_Start(TraceName);

//After some time...
FirebasePerformance_Trace_Stop(TraceName);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_Trace_Attribute_Remove

This function removes an already added attribute from the Traces. If the trace has been stopped, this method returns without removing the attribute.

> [!NOTE]
>
>  This function is only available in Android.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_Trace_Attribute_Remove(name, attribute)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Trace name|
|attribute|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the attribute to be removed from the running Traces.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName);
FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1");
FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2");
show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"));
show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName));
FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10);
FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1);
show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"));
FirebasePerformance_Trace_Start(TraceName);

//After some time...
FirebasePerformance_Trace_Stop(TraceName);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_Trace_Create

This function creates a Trace object with given name.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_Trace_Create(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Trace name|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName);
FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1");
FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2");
show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"));
show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName));
FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10);
FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1);
show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"));
FirebasePerformance_Trace_Start(TraceName);

//After some time...
FirebasePerformance_Trace_Stop(TraceName);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_Trace_Metric_GetLong

This function gets the value of the metric with the given name in the current trace. If a metric with the given name doesn't exist, it is NOT created and a 0 is returned. This method is atomic.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_Trace_Metric_GetLong(name, metric)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Trace name|
|metric|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Metric name|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName);
FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1");
FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2");
show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"));
show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName));
FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10);
FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1);
show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"));
FirebasePerformance_Trace_Start(TraceName);

//After some time...
FirebasePerformance_Trace_Stop(TraceName);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_Trace_Metric_Increment

This function atomically increments the metric with the given name in this trace by the incrementBy value. If the metric does not exist, a new one will be created. If the trace has not been started or has already been stopped, returns immediately without taking action.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_Trace_Metric_Increment(name, metric, value)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Trace name|
|metric|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Metric name|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Amount by which the metric has to be incremented.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName);
FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1");
FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2");
show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"));
show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName));
FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10);
FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1);
show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"));
FirebasePerformance_Trace_Start(TraceName);

//After some time...
FirebasePerformance_Trace_Stop(TraceName);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_Trace_Metric_Put

This function sets the value of the metric with the given name in this trace to the value provided. If a metric with the given name doesn't exist, a new one will be created. If the trace has not been started or has already been stopped, returns immediately without taking action. This method is atomic.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_Trace_Metric_Put(name, metric, value)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Trace name|
|metric|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Metric name|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to which the metric should be set to.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName);
FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1");
FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2");
show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"));
show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName));
FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10);
FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1);
show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"));
FirebasePerformance_Trace_Start(TraceName);

//After some time...
FirebasePerformance_Trace_Stop(TraceName);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_Trace_Start

This function starts the trace.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_Trace_Start(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The trace name|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName);
FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1");
FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2");
show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"));
show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName));
FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10);
FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1);
show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"));
FirebasePerformance_Trace_Start(TraceName);

//After some time...
FirebasePerformance_Trace_Stop(TraceName);
```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# FirebasePerformance_Trace_Stop

This function stops the trace with the given name.

<br>

**Syntax:**

> ```gml
> FirebasePerformance_Trace_Stop(name)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Trace name|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName);
FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1");
FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2");
show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"));
show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName));
FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10);
FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1);
show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"));
FirebasePerformance_Trace_Start(TraceName);

//After some time...
FirebasePerformance_Trace_Stop(TraceName);
```
The above code shows a code example.

<br>

<br>
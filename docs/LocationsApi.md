# LocationsApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createLocation**](LocationsApi.md#createLocation) | **POST** /locations | Create a location |
| [**deleteLocation**](LocationsApi.md#deleteLocation) | **DELETE** /locations/{id} | Delete a location |
| [**findLocation**](LocationsApi.md#findLocation) | **GET** /locations/lookup | Look up candidate locations |
| [**listLocations**](LocationsApi.md#listLocations) | **GET** /dimensions/locations | List locations |
| [**updateLocation**](LocationsApi.md#updateLocation) | **PATCH** /locations/{id} | Rename a location |


<a id="createLocation"></a>
# **createLocation**
> LocationResponse createLocation(locationCreateRequest)

Create a location

Saves a city as a tracking location in a project from either a city name query or explicit coordinates. kind is optional and only accepts city for now. When a query matches several ambiguous places, returns 422 ERR_LOCATION_AMBIGUOUS with the candidates list in error.meta.candidates. Coordinates, kind and country_code are fixed after creation. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = LocationsApi()
val locationCreateRequest : LocationCreateRequest =  // LocationCreateRequest | 
try {
    val result : LocationResponse = apiInstance.createLocation(locationCreateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling LocationsApi#createLocation")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling LocationsApi#createLocation")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **locationCreateRequest** | [**LocationCreateRequest**](LocationCreateRequest.md)|  | |

### Return type

[**LocationResponse**](LocationResponse.md)

### Authorization


Configure BearerAuth statically:
```kotlin
ApiClient.accessToken = ""
```
Configure BearerAuth dynamically:
```kotlin
apiInstance.accessTokenProvider = { "" }
```

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a id="deleteLocation"></a>
# **deleteLocation**
> LocationDeleteResponse deleteLocation(id, projectId, deletePrompts)

Delete a location

Discards a saved tracking location from a project. When tracked prompts still belong to the location, returns 409 ERR_LOCATION_IN_USE with error.meta.prompts_count unless delete_prompts&#x3D;true is passed to delete those prompts first. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = LocationsApi()
val id : kotlin.Int = 56 // kotlin.Int | Saved location ID
val projectId : kotlin.Int = 56 // kotlin.Int | Project ID
val deletePrompts : kotlin.Boolean = true // kotlin.Boolean | When true, also deletes tracked prompts attached to this location before discarding it
try {
    val result : LocationDeleteResponse = apiInstance.deleteLocation(id, projectId, deletePrompts)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling LocationsApi#deleteLocation")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling LocationsApi#deleteLocation")
    e.printStackTrace()
}
```

### Parameters
| **id** | **kotlin.Int**| Saved location ID | |
| **projectId** | **kotlin.Int**| Project ID | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **deletePrompts** | **kotlin.Boolean**| When true, also deletes tracked prompts attached to this location before discarding it | [optional] [default to false] |

### Return type

[**LocationDeleteResponse**](LocationDeleteResponse.md)

### Authorization


Configure BearerAuth statically:
```kotlin
ApiClient.accessToken = ""
```
Configure BearerAuth dynamically:
```kotlin
apiInstance.accessTokenProvider = { "" }
```

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="findLocation"></a>
# **findLocation**
> LocationLookupResponse findLocation(projectId, query, countryCode)

Look up candidate locations

Searches for candidate cities matching a query string and returns up to six normalized candidates in the canonical location format without saving them. Pass an optional country_code to narrow matches to one supported country. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = LocationsApi()
val projectId : kotlin.Int = 56 // kotlin.Int | Project ID
val query : kotlin.String = query_example // kotlin.String | City name to search for (at least 2 characters)
val countryCode : kotlin.String = countryCode_example // kotlin.String | Optional ISO 3166-1 alpha-2 country code to narrow candidates to one supported country (e.g. US, ES)
try {
    val result : LocationLookupResponse = apiInstance.findLocation(projectId, query, countryCode)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling LocationsApi#findLocation")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling LocationsApi#findLocation")
    e.printStackTrace()
}
```

### Parameters
| **projectId** | **kotlin.Int**| Project ID | |
| **query** | **kotlin.String**| City name to search for (at least 2 characters) | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **countryCode** | **kotlin.String**| Optional ISO 3166-1 alpha-2 country code to narrow candidates to one supported country (e.g. US, ES) | [optional] |

### Return type

[**LocationLookupResponse**](LocationLookupResponse.md)

### Authorization


Configure BearerAuth statically:
```kotlin
ApiClient.accessToken = ""
```
Configure BearerAuth dynamically:
```kotlin
apiInstance.accessTokenProvider = { "" }
```

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="listLocations"></a>
# **listLocations**
> LocationsListResponse listLocations(projectId, countryCode, output)

List locations

Lists the saved tracking locations for a project, optionally narrowed by country_code, together with each location&#39;s tracked prompt count. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = LocationsApi()
val projectId : kotlin.Int = 56 // kotlin.Int | Project ID
val countryCode : kotlin.String = countryCode_example // kotlin.String | One ISO country code or a comma-separated list (e.g. US,GB,DE)
val output : kotlin.String = output_example // kotlin.String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
try {
    val result : LocationsListResponse = apiInstance.listLocations(projectId, countryCode, output)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling LocationsApi#listLocations")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling LocationsApi#listLocations")
    e.printStackTrace()
}
```

### Parameters
| **projectId** | **kotlin.Int**| Project ID | |
| **countryCode** | **kotlin.String**| One ISO country code or a comma-separated list (e.g. US,GB,DE) | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **output** | **kotlin.String**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] [enum: flat, csv] |

### Return type

[**LocationsListResponse**](LocationsListResponse.md)

### Authorization


Configure BearerAuth statically:
```kotlin
ApiClient.accessToken = ""
```
Configure BearerAuth dynamically:
```kotlin
apiInstance.accessTokenProvider = { "" }
```

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="updateLocation"></a>
# **updateLocation**
> LocationResponse updateLocation(id, locationUpdateRequest)

Rename a location

Renames a saved tracking location. Only label can be changed; coordinates, kind and country_code remain fixed after creation. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = LocationsApi()
val id : kotlin.Int = 56 // kotlin.Int | Saved location ID
val locationUpdateRequest : LocationUpdateRequest =  // LocationUpdateRequest | 
try {
    val result : LocationResponse = apiInstance.updateLocation(id, locationUpdateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling LocationsApi#updateLocation")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling LocationsApi#updateLocation")
    e.printStackTrace()
}
```

### Parameters
| **id** | **kotlin.Int**| Saved location ID | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **locationUpdateRequest** | [**LocationUpdateRequest**](LocationUpdateRequest.md)|  | |

### Return type

[**LocationResponse**](LocationResponse.md)

### Authorization


Configure BearerAuth statically:
```kotlin
ApiClient.accessToken = ""
```
Configure BearerAuth dynamically:
```kotlin
apiInstance.accessTokenProvider = { "" }
```

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


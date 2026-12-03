# FactCheckApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getFactCheckFinding**](FactCheckApi.md#getFactCheckFinding) | **GET** /fact_check/findings/{id} | Get a Fact Check finding (Scale plan or above) |
| [**getFactCheckSummary**](FactCheckApi.md#getFactCheckSummary) | **GET** /fact_check/summary | Fact Check summary (Scale plan or above) |
| [**listFactCheckFacts**](FactCheckApi.md#listFactCheckFacts) | **GET** /fact_check/facts | List Fact Check facts (Scale plan or above) |
| [**listFactCheckFindings**](FactCheckApi.md#listFactCheckFindings) | **GET** /fact_check/findings | List Fact Check findings (Scale plan or above) |
| [**listFactCheckSheets**](FactCheckApi.md#listFactCheckSheets) | **GET** /fact_check/sheets | List Fact Check fact sheets (Scale plan or above) |


<a id="getFactCheckFinding"></a>
# **getFactCheckFinding**
> FactCheckFindingResponse getFactCheckFinding(id, projectId, range, from, to)

Get a Fact Check finding (Scale plan or above)

One finding from GET /fact_check/findings: title (what AI answers say), truth, explanation (why it is wrong) with the evidence quote and URL from the brand&#39;s site, the fact it contradicts, answers in the window that repeat it and their share of the answers checked, answers per AI model and the five latest example answers (claim, quote, prompt, model, app_url), all time. pages lists the cited pages that state the error, each with its verdict, quote, ownership (owned, competitor or third_party) and action (update_page, request_correction or publish_correction); pages_checked is false while they are still being read. series is the share per tracking period over the window, and fix_impact, once the finding is marked fixed, compares how often answers repeated it in the 30 days before the fix and since (share null when no answer was checked in that span). series is empty and fix_impact null for a not_error finding. A fact sheet&#39;s finding is read with that sheet&#39;s results, and fact_sheet names the sheet (null for a finding of the checks against the website). An id the project does not show, or any id while Fact Check is off, returns 404 ERR_NOT_FOUND. Requires the Scale plan or above.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = FactCheckApi()
val id : kotlin.Int = 56 // kotlin.Int | The finding id from GET /fact_check/findings
val projectId : kotlin.Int = 56 // kotlin.Int | Project ID
val range : kotlin.Int = 56 // kotlin.Int | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to.
val from : java.time.LocalDate = 2013-10-20 // java.time.LocalDate | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today.
val to : java.time.LocalDate = 2013-10-20 // java.time.LocalDate | End date (YYYY-MM-DD), inclusive. Defaults to today.
try {
    val result : FactCheckFindingResponse = apiInstance.getFactCheckFinding(id, projectId, range, from, to)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FactCheckApi#getFactCheckFinding")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FactCheckApi#getFactCheckFinding")
    e.printStackTrace()
}
```

### Parameters
| **id** | **kotlin.Int**| The finding id from GET /fact_check/findings | |
| **projectId** | **kotlin.Int**| Project ID | |
| **range** | **kotlin.Int**| Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [optional] |
| **from** | **java.time.LocalDate**| Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **to** | **java.time.LocalDate**| End date (YYYY-MM-DD), inclusive. Defaults to today. | [optional] |

### Return type

[**FactCheckFindingResponse**](FactCheckFindingResponse.md)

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

<a id="getFactCheckSummary"></a>
# **getFactCheckSummary**
> FactCheckSummaryResponse getFactCheckSummary(projectId, factSheetId, range, from, to, model)

Fact Check summary (Scale plan or above)

Whether Fact Check is on for the project and, over the window, the accuracy: the percentage of checked AI answers that hold no confirmed error about the brand (null until an answer was checked), with answers_checked and answers_with_error, and the accuracy per tracking period (accuracy_series, granularity day, week or month from the account tracking cadence). findings counts the findings with answers in the window by status: confirmed errors, partly_true claims (true only for some plans or cases, counted against nothing) and not_error (reviewed as correct); pages_stating_errors counts the cited pages that state a confirmed error. Fact Check reads facts from the brand&#39;s own website and checks AI answers against them; a second pass against the live site confirms each error before it counts. first_results_at is null until the first check finished, and first_check counts its progress; answers_waiting and findings_verifying count the work still queued. Those three cover the fact sheet named by fact_sheet_id, or the checks against the website without it, whatever the window or model; model narrows every other count to one AI model. With enabled false (Fact Check is off for the project) every count is zero and accuracy null. fact_sheet_id reads one fact sheet (GET /fact_check/sheets) instead of the checks against the website: every count is that sheet&#39;s, fact_sheet names it, and facts_status, facts_refreshed_at and first_results_at, which describe the website, are null. Requires the Scale plan or above: otherwise ERR_PLAN_REQUIRED. Not available on a white-label portal domain (ERR_INTEGRATION_UNAVAILABLE).

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = FactCheckApi()
val projectId : kotlin.Int = 56 // kotlin.Int | Project ID
val factSheetId : kotlin.Int = 56 // kotlin.Int | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND.
val range : kotlin.Int = 56 // kotlin.Int | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to.
val from : java.time.LocalDate = 2013-10-20 // java.time.LocalDate | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today.
val to : java.time.LocalDate = 2013-10-20 // java.time.LocalDate | End date (YYYY-MM-DD), inclusive. Defaults to today.
val model : kotlin.String = model_example // kotlin.String | Filter by one AI model. It must be a model enabled for the API key's user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message.
try {
    val result : FactCheckSummaryResponse = apiInstance.getFactCheckSummary(projectId, factSheetId, range, from, to, model)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FactCheckApi#getFactCheckSummary")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FactCheckApi#getFactCheckSummary")
    e.printStackTrace()
}
```

### Parameters
| **projectId** | **kotlin.Int**| Project ID | |
| **factSheetId** | **kotlin.Int**| A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **range** | **kotlin.Int**| Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [optional] |
| **from** | **java.time.LocalDate**| Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | [optional] |
| **to** | **java.time.LocalDate**| End date (YYYY-MM-DD), inclusive. Defaults to today. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **model** | **kotlin.String**| Filter by one AI model. It must be a model enabled for the API key&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | [optional] [enum: chatgpt, perplexity, ai_mode, ai_overview, gemini, copilot, amazon_rufus, claude, grok, deepseek, naver_ai, baidu_ai, meta_ai, naver_ai_tab, qwen, doubao, bing_ai_mode, bing_ai_overview] |

### Return type

[**FactCheckSummaryResponse**](FactCheckSummaryResponse.md)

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

<a id="listFactCheckFacts"></a>
# **listFactCheckFacts**
> FactCheckFactsResponse listFactCheckFacts(projectId, factSheetId, status, output)

List Fact Check facts (Scale plan or above)

The facts Fact Check checks AI answers against: statements about the brand read from its own website, or set by the brand&#39;s team (team true; origin customer_edit when reworded, with the site&#39;s wording in original_statement, manual when added by hand, customer_choice when the team picked a side), each with its topic, source_url and observed_on. status active facts are in use; conflict facts are what the site says against itself or against the team&#39;s fact, grouped by conflict_key, waiting for the team to pick the true one in the app; off facts were turned off by the team and are never used until turned back on. Omit status for all three. facts_status says whether the site is being read (building), was read (ready) or the last read failed, and facts_refreshed_at when it was last read; at most max_facts facts are active. fact_sheet_id lists one fact sheet&#39;s facts instead (GET /fact_check/sheets), each with its period when it has one; facts_status and facts_refreshed_at are null then. Empty, with enabled false, when Fact Check is off for the project. Requires the Scale plan or above.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = FactCheckApi()
val projectId : kotlin.Int = 56 // kotlin.Int | Project ID
val factSheetId : kotlin.Int = 56 // kotlin.Int | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND.
val status : kotlin.String = status_example // kotlin.String | active (in use), conflict (waiting for the team to pick a side) or off (turned off). Omit for all three.
val output : kotlin.String = output_example // kotlin.String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
try {
    val result : FactCheckFactsResponse = apiInstance.listFactCheckFacts(projectId, factSheetId, status, output)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FactCheckApi#listFactCheckFacts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FactCheckApi#listFactCheckFacts")
    e.printStackTrace()
}
```

### Parameters
| **projectId** | **kotlin.Int**| Project ID | |
| **factSheetId** | **kotlin.Int**| A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **status** | **kotlin.String**| active (in use), conflict (waiting for the team to pick a side) or off (turned off). Omit for all three. | [optional] [enum: active, conflict, off] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **output** | **kotlin.String**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] [enum: flat, csv] |

### Return type

[**FactCheckFactsResponse**](FactCheckFactsResponse.md)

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

<a id="listFactCheckFindings"></a>
# **listFactCheckFindings**
> FactCheckFindingsResponse listFactCheckFindings(projectId, factSheetId, range, from, to, status, model, fixed, page, perPage, output)

List Fact Check findings (Scale plan or above)

The findings with answers in the window: wrong statements AI answers make about the brand, each grouping every answer that repeats it. Each row carries the title (what the answers say), the truth (from the brand&#39;s facts), topic, severity (high for pricing, plans and policies, medium for product and coverage, low otherwise), answers in the window, share (percentage of the answers checked in the window that repeat it), last_seen_at, fixed_at (when someone marked its source fixed in the app), own_site (a page of the brand&#39;s own site states it, so the fix is on that site), fact_id and app_url. status confirmed (default) lists the errors a second pass against the live site confirmed; partly_true lists claims true only for some plans or cases; not_error lists the ones reviewed as correct. The most serious come first, then the most repeated. fixed&#x3D;true or false keeps only the findings marked fixed or not; model keeps only the answers of one AI model, for answers and share alike. A finding whose fact the brand&#39;s team turned off is left out. fact_sheet_id lists one fact sheet&#39;s findings (GET /fact_check/sheets) instead of the checks against the website; a fact sheet&#39;s findings are always high severity. Empty, with enabled false, when Fact Check is off for the project. Requires the Scale plan or above.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = FactCheckApi()
val projectId : kotlin.Int = 56 // kotlin.Int | Project ID
val factSheetId : kotlin.Int = 56 // kotlin.Int | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND.
val range : kotlin.Int = 56 // kotlin.Int | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to.
val from : java.time.LocalDate = 2013-10-20 // java.time.LocalDate | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today.
val to : java.time.LocalDate = 2013-10-20 // java.time.LocalDate | End date (YYYY-MM-DD), inclusive. Defaults to today.
val status : kotlin.String = status_example // kotlin.String | confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct.
val model : kotlin.String = model_example // kotlin.String | Filter by one AI model. It must be a model enabled for the API key's user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message.
val fixed : kotlin.Boolean = true // kotlin.Boolean | true: only findings marked fixed; false: only those not marked fixed. Omit for both.
val page : kotlin.Int = 56 // kotlin.Int | 
val perPage : kotlin.Int = 56 // kotlin.Int | 
val output : kotlin.String = output_example // kotlin.String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
try {
    val result : FactCheckFindingsResponse = apiInstance.listFactCheckFindings(projectId, factSheetId, range, from, to, status, model, fixed, page, perPage, output)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FactCheckApi#listFactCheckFindings")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FactCheckApi#listFactCheckFindings")
    e.printStackTrace()
}
```

### Parameters
| **projectId** | **kotlin.Int**| Project ID | |
| **factSheetId** | **kotlin.Int**| A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **range** | **kotlin.Int**| Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [optional] |
| **from** | **java.time.LocalDate**| Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | [optional] |
| **to** | **java.time.LocalDate**| End date (YYYY-MM-DD), inclusive. Defaults to today. | [optional] |
| **status** | **kotlin.String**| confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct. | [optional] [default to Status.confirmed] [enum: confirmed, partly_true, not_error] |
| **model** | **kotlin.String**| Filter by one AI model. It must be a model enabled for the API key&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | [optional] [enum: chatgpt, perplexity, ai_mode, ai_overview, gemini, copilot, amazon_rufus, claude, grok, deepseek, naver_ai, baidu_ai, meta_ai, naver_ai_tab, qwen, doubao, bing_ai_mode, bing_ai_overview] |
| **fixed** | **kotlin.Boolean**| true: only findings marked fixed; false: only those not marked fixed. Omit for both. | [optional] |
| **page** | **kotlin.Int**|  | [optional] [default to 1] |
| **perPage** | **kotlin.Int**|  | [optional] [default to 20] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **output** | **kotlin.String**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] [enum: flat, csv] |

### Return type

[**FactCheckFindingsResponse**](FactCheckFindingsResponse.md)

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

<a id="listFactCheckSheets"></a>
# **listFactCheckSheets**
> FactCheckSheetsResponse listFactCheckSheets(projectId, status, page, perPage, output)

List Fact Check fact sheets (Scale plan or above)

The project&#39;s fact sheets. A fact sheet holds the facts the brand&#39;s team set for one subject, such as its results for a period, a product launch, a policy or an event, and checks the answers to one collection&#39;s prompts against them instead of against the facts read from the website. status draft sheets check nothing yet; active sheets check answers from checks_from until checks_until, or until another sheet of the same collection replaces them; archived sheets keep their results. period is null when the facts are simply true now. Each row counts its accepted facts, the answers it checked to date and its confirmed errors. Active sheets come first, then drafts, then archived ones, the latest first. Pass an id as fact_sheet_id to GET /fact_check/summary, /fact_check/findings or /fact_check/facts for its results. Empty, with enabled false, when Fact Check is off for the project. Requires the Scale plan or above.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = FactCheckApi()
val projectId : kotlin.Int = 56 // kotlin.Int | Project ID
val status : kotlin.String = status_example // kotlin.String | draft, active or archived. Omit for all three.
val page : kotlin.Int = 56 // kotlin.Int | 
val perPage : kotlin.Int = 56 // kotlin.Int | 
val output : kotlin.String = output_example // kotlin.String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
try {
    val result : FactCheckSheetsResponse = apiInstance.listFactCheckSheets(projectId, status, page, perPage, output)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FactCheckApi#listFactCheckSheets")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FactCheckApi#listFactCheckSheets")
    e.printStackTrace()
}
```

### Parameters
| **projectId** | **kotlin.Int**| Project ID | |
| **status** | **kotlin.String**| draft, active or archived. Omit for all three. | [optional] [enum: draft, active, archived] |
| **page** | **kotlin.Int**|  | [optional] [default to 1] |
| **perPage** | **kotlin.Int**|  | [optional] [default to 20] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **output** | **kotlin.String**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] [enum: flat, csv] |

### Return type

[**FactCheckSheetsResponse**](FactCheckSheetsResponse.md)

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


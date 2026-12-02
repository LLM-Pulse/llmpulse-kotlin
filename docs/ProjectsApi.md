# ProjectsApi

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createProject**](ProjectsApi.md#createProject) | **POST** /projects | Create a project (fast mode) |
| [**createProjectDraft**](ProjectsApi.md#createProjectDraft) | **POST** /project_drafts | Start a project draft (wizard step 1) |
| [**deleteProject**](ProjectsApi.md#deleteProject) | **DELETE** /projects/{id} | Delete a project |
| [**finalizeProjectDraft**](ProjectsApi.md#finalizeProjectDraft) | **POST** /project_drafts/{id}/finalize | Finalize a draft into a real project |
| [**getProjectDetails**](ProjectsApi.md#getProjectDetails) | **GET** /dimensions/projects/{id} | Project details |
| [**getProjectDraft**](ProjectsApi.md#getProjectDraft) | **GET** /project_drafts/{id} | Read a project draft |
| [**listLocales**](ProjectsApi.md#listLocales) | **GET** /dimensions/locales | List locales with data |
| [**listModels**](ProjectsApi.md#listModels) | **GET** /dimensions/models | List models with data |
| [**listProjects**](ProjectsApi.md#listProjects) | **GET** /dimensions/projects | List projects |
| [**updateProject**](ProjectsApi.md#updateProject) | **PATCH** /projects/{id} | Update a project profile (Brand Book) |
| [**updateProjectDraft**](ProjectsApi.md#updateProjectDraft) | **PATCH** /project_drafts/{id} | Submit a wizard step |


<a id="createProject"></a>
# **createProject**
> ProjectCreateResponse createProject(projectCreateRequest)

Create a project (fast mode)

Create a complete project in one call: project fields, prompts (queued for execution and categorization), collections tagging those prompts, competitors, weekly email subscription. With pitch true it creates a pitch project instead: a one-off snapshot for a prospect that runs once, takes no project slot and is deleted after 90 days unless converted; ERR_PLAN_REQUIRED when the account is below the Scale tier, on a trial or not an agency or platform account (error.meta.access says which), ERR_QUOTA_EXCEEDED when the month&#39;s pitch projects are used (error.meta.resets_on), ERR_INVALID_PARAM for more than 100 prompts or a domain the account tracks or pitched in the last 90 days. A prompt over 2,000 bytes returns ERR_INVALID_PARAM with error.meta.reason prompt_too_long before anything is created. Accounts billed per project type under a pricing agreement choose the project&#39;s type with project_type (such as core or lean; omitted, the account&#39;s default type), which sets its prompt cap and its price. The response lists same_domain_projects so an accidental duplicate is visible; it never blocks the create. Its prompts get their first answers within about 24 hours, as far as the account&#39;s allowance of AI answers for the cycle covers them; the rest run when the allowance resets. Idempotent via &#x60;external_identifier&#x60; (embed-enabled accounts only; replay returns 200 with the existing project). Requires a &#x60;read_write&#x60; scope API key.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = ProjectsApi()
val projectCreateRequest : ProjectCreateRequest =  // ProjectCreateRequest | 
try {
    val result : ProjectCreateResponse = apiInstance.createProject(projectCreateRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProjectsApi#createProject")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProjectsApi#createProject")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **projectCreateRequest** | [**ProjectCreateRequest**](ProjectCreateRequest.md)|  | |

### Return type

[**ProjectCreateResponse**](ProjectCreateResponse.md)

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

<a id="createProjectDraft"></a>
# **createProjectDraft**
> ProjectDraftResponse createProjectDraft(createProjectDraftRequest)

Start a project draft (wizard step 1)

Start the multi-step project-creation wizard. Returns a draft_id plus AI suggestions (name, description, industry, brand aliases) for the URL. Cold URLs can take up to ~2 minutes to analyze; pass suggest&#x3D;false to skip AI and respond instantly. Drafts expire after 24h. Requires a &#x60;read_write&#x60; scope API key.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = ProjectsApi()
val createProjectDraftRequest : CreateProjectDraftRequest =  // CreateProjectDraftRequest | 
try {
    val result : ProjectDraftResponse = apiInstance.createProjectDraft(createProjectDraftRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProjectsApi#createProjectDraft")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProjectsApi#createProjectDraft")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **createProjectDraftRequest** | [**CreateProjectDraftRequest**](CreateProjectDraftRequest.md)|  | |

### Return type

[**ProjectDraftResponse**](ProjectDraftResponse.md)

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

<a id="deleteProject"></a>
# **deleteProject**
> ProjectDeleteResponse deleteProject(id)

Delete a project

Deletes a project, like Delete Project in Project Settings. The project disappears at once from the app, GET /dimensions/projects and every other endpoint, and frees a project slot. For 14 days it can be restored in the app (Account Settings &gt; Deleted projects; there is no restore endpoint); after that a background job deletes its prompts, answers, mentions, citations, sentiment, competitors and metrics history for good. API keys limited to it stop reaching it at once and reach it again if it is restored; once it is deleted for good they lose it, and a key left with no project is revoked. A project that is already being deleted, or that the key cannot see, answers ERR_PROJECT_NOT_FOUND. Requires an account-wide &#x60;read_write&#x60; scope API key: a key limited to some projects answers ERR_KEY_PROJECT_SCOPED. A team member needs permission to delete projects.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = ProjectsApi()
val id : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ProjectDeleteResponse = apiInstance.deleteProject(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProjectsApi#deleteProject")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProjectsApi#deleteProject")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **kotlin.Int**|  | |

### Return type

[**ProjectDeleteResponse**](ProjectDeleteResponse.md)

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

<a id="finalizeProjectDraft"></a>
# **finalizeProjectDraft**
> finalizeProjectDraft(id, finalizeProjectDraftRequest)

Finalize a draft into a real project

Creates the project with all accumulated draft data (same effects as POST /projects). Idempotent: finalizing an already-finalized draft returns 200 with the existing project. Optional overrides: weekly_email_subscribed, execute_prompts_immediately.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = ProjectsApi()
val id : kotlin.String = id_example // kotlin.String | 
val finalizeProjectDraftRequest : FinalizeProjectDraftRequest =  // FinalizeProjectDraftRequest | 
try {
    apiInstance.finalizeProjectDraft(id, finalizeProjectDraftRequest)
} catch (e: ClientException) {
    println("4xx response calling ProjectsApi#finalizeProjectDraft")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProjectsApi#finalizeProjectDraft")
    e.printStackTrace()
}
```

### Parameters
| **id** | **kotlin.String**|  | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **finalizeProjectDraftRequest** | [**FinalizeProjectDraftRequest**](FinalizeProjectDraftRequest.md)|  | [optional] |

### Return type

null (empty response body)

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

<a id="getProjectDetails"></a>
# **getProjectDetails**
> ProjectDetails getProjectDetails(id)

Project details

Detailed info for one project: matching_names, additional_owned_domains, industry, business model, primary products, target audience, brand voice, locale, app store IDs, prompt_limit (the project&#39;s own prompt cap, null without one), project_type (the pricing agreement type the project is billed as, such as core or lean, null without one), stats (incl. prompts_by_brand_kind counts and prompts_available, how many prompts can still be added: the lower of the project&#39;s free slots and the account&#39;s remaining prompts, null when neither caps it), data_coverage (models, countries and languages with data), the status of each data connection (search_console, ai_traffic, agent_traffic) with the connect_url where the user connects it, and for a pitch project its pitch_expires_at and pitch_run (when it ran, the AI models it asked and how many answers arrived).

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = ProjectsApi()
val id : kotlin.Int = 56 // kotlin.Int | 
try {
    val result : ProjectDetails = apiInstance.getProjectDetails(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProjectsApi#getProjectDetails")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProjectsApi#getProjectDetails")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **kotlin.Int**|  | |

### Return type

[**ProjectDetails**](ProjectDetails.md)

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

<a id="getProjectDraft"></a>
# **getProjectDraft**
> ProjectDraftResponse getProjectDraft(id, includeSuggestions)

Read a project draft

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = ProjectsApi()
val id : kotlin.String = id_example // kotlin.String | Draft id (draft_...)
val includeSuggestions : kotlin.Boolean = true // kotlin.Boolean | Cache-only: returns suggestions for the current step if already generated, never triggers AI
try {
    val result : ProjectDraftResponse = apiInstance.getProjectDraft(id, includeSuggestions)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProjectsApi#getProjectDraft")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProjectsApi#getProjectDraft")
    e.printStackTrace()
}
```

### Parameters
| **id** | **kotlin.String**| Draft id (draft_...) | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **includeSuggestions** | **kotlin.Boolean**| Cache-only: returns suggestions for the current step if already generated, never triggers AI | [optional] [default to false] |

### Return type

[**ProjectDraftResponse**](ProjectDraftResponse.md)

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

<a id="listLocales"></a>
# **listLocales**
> LocalesResponse listLocales(projectId)

List locales with data

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = ProjectsApi()
val projectId : kotlin.Int = 56 // kotlin.Int | Project ID
try {
    val result : LocalesResponse = apiInstance.listLocales(projectId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProjectsApi#listLocales")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProjectsApi#listLocales")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **projectId** | **kotlin.Int**| Project ID | |

### Return type

[**LocalesResponse**](LocalesResponse.md)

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

<a id="listModels"></a>
# **listModels**
> ModelsResponse listModels(projectId)

List models with data

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = ProjectsApi()
val projectId : kotlin.Int = 56 // kotlin.Int | Project ID
try {
    val result : ModelsResponse = apiInstance.listModels(projectId)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProjectsApi#listModels")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProjectsApi#listModels")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **projectId** | **kotlin.Int**| Project ID | |

### Return type

[**ModelsResponse**](ModelsResponse.md)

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

<a id="listProjects"></a>
# **listProjects**
> ListProjects200Response listProjects(pitch, output)

List projects

All projects accessible with your API key. Pitch projects, one-off snapshots deleted 90 days after they are created, are left out unless pitch is include or only.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = ProjectsApi()
val pitch : kotlin.String = pitch_example // kotlin.String | exclude (default) leaves pitch projects out, include lists them with the tracked projects, only lists pitch projects alone
val output : kotlin.String = output_example // kotlin.String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.
try {
    val result : ListProjects200Response = apiInstance.listProjects(pitch, output)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProjectsApi#listProjects")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProjectsApi#listProjects")
    e.printStackTrace()
}
```

### Parameters
| **pitch** | **kotlin.String**| exclude (default) leaves pitch projects out, include lists them with the tracked projects, only lists pitch projects alone | [optional] [default to Pitch.exclude] [enum: exclude, include, only] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **output** | **kotlin.String**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] [enum: flat, csv] |

### Return type

[**ListProjects200Response**](ListProjects200Response.md)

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

<a id="updateProject"></a>
# **updateProject**
> ProjectUpdateResponse updateProject(id, updateProjectRequest)

Update a project profile (Brand Book)

Updates the project name and profile, the same fields as Project Settings: name, brand_name, description, industry, business_model (plus business_model_other when it is OTHER), target_audience, brand_voice, goals, primary_products, matching_names, and the additional owned domains (additional_owned_domains). Send only the fields to change; unknown fields are rejected, and a request is applied whole or not at all. All seven Brand Book fields feed every GEO Writer task and prompt suggestions; only industry, description, and target_audience help Recommendations. A matching_names change re-runs mention/citation matching over the project history in the background, and an additional_owned_domains change reprocesses the past answers that cite an added or removed domain (rematching&#x3D;true); further edits are rejected while that runs. Only the account owner can send additional_owned_domains: a team member key gets ERR_INSUFFICIENT_PERMISSION and nothing is applied. prompt_limit sets or (null) removes the project&#39;s own prompt cap, as in Account Settings &gt; Prompt Limits. Only the account owner or a co-owner whose permissions grant Projects update can send it (Account Settings &gt; Prompt Limits lets any co-owner change it; here a co-owner, like every team member, also needs Projects update): any other team member gets ERR_INSUFFICIENT_PERMISSION, and a key limited to some projects ERR_KEY_PROJECT_SCOPED, with nothing applied. A request that sends only prompt_limit is applied even while a rematch runs. project_type, for accounts billed per project type under a pricing agreement and sent on its own, moves the project to another of the account&#39;s types (such as core or lean): the new type&#39;s prompt cap applies at once and its price from the next renewal; it follows the prompt_limit rules on who may send it. pitch false, sent on its own, converts a pitch project into a tracked project, like Convert in the app: it keeps its answers and metrics, is no longer deleted, takes a project slot, and its prompts count against the prompt quota and run on the account&#39;s schedule from the next run. It cannot be undone and does not give back the month&#39;s pitch project. Converting needs the Projects update and create permissions (ERR_INSUFFICIENT_PERMISSION) and a key for the whole account (ERR_KEY_PROJECT_SCOPED); ERR_LIMIT_REACHED, with error.meta.limit, when the account has no project slot or prompts left or the project has more prompts or competitors than the plan allows per project, and ERR_INVALID_PARAM when the project is not a live pitch project. A pitch project&#39;s website, brand name, matching names, country, language and prompt limit (and name while it has no brand name) are fixed from creation: changing one returns ERR_INVALID_PARAM, so convert it with pitch false first. Requires a &#x60;read_write&#x60; scope API key.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = ProjectsApi()
val id : kotlin.Int = 56 // kotlin.Int | 
val updateProjectRequest : UpdateProjectRequest =  // UpdateProjectRequest | 
try {
    val result : ProjectUpdateResponse = apiInstance.updateProject(id, updateProjectRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProjectsApi#updateProject")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProjectsApi#updateProject")
    e.printStackTrace()
}
```

### Parameters
| **id** | **kotlin.Int**|  | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **updateProjectRequest** | [**UpdateProjectRequest**](UpdateProjectRequest.md)|  | |

### Return type

[**ProjectUpdateResponse**](ProjectUpdateResponse.md)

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

<a id="updateProjectDraft"></a>
# **updateProjectDraft**
> ProjectDraftResponse updateProjectDraft(id, updateProjectDraftRequest)

Submit a wizard step

Submit one step (details, prompts, competitors, owned_media). Strict forward gating: a step is only accepted when every previous step is complete (&#x60;ERR_DRAFT_STATE&#x60; otherwise); completed steps can be resubmitted. Responds with the updated draft plus AI suggestions for the next step.

### Example
```kotlin
// Import classes:
//import ai.llmpulse.sdk.infrastructure.*
//import ai.llmpulse.sdk.models.*

val apiInstance = ProjectsApi()
val id : kotlin.String = id_example // kotlin.String | 
val updateProjectDraftRequest : UpdateProjectDraftRequest =  // UpdateProjectDraftRequest | 
try {
    val result : ProjectDraftResponse = apiInstance.updateProjectDraft(id, updateProjectDraftRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling ProjectsApi#updateProjectDraft")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling ProjectsApi#updateProjectDraft")
    e.printStackTrace()
}
```

### Parameters
| **id** | **kotlin.String**|  | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **updateProjectDraftRequest** | [**UpdateProjectDraftRequest**](UpdateProjectDraftRequest.md)|  | |

### Return type

[**ProjectDraftResponse**](ProjectDraftResponse.md)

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


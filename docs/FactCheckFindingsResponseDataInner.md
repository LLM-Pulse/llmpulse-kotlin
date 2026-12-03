
# FactCheckFindingsResponseDataInner

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **id** | **kotlin.Int** |  |  |
| **title** | **kotlin.String** | What the AI answers say |  |
| **topic** | [**inline**](#Topic) |  |  |
| **severity** | [**inline**](#Severity) |  |  |
| **status** | [**inline**](#Status) |  |  |
| **answers** | **kotlin.Int** | Answers in the window that repeat it |  |
| **share** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | Percentage of the answers checked in the window that repeat it, 0 to 100 |  |
| **truth** | **kotlin.String** | What is true, from the brand&#39;s facts |  [optional] |
| **fixedAt** | [**java.time.OffsetDateTime**](java.time.OffsetDateTime.md) | When someone marked the source of the error fixed |  [optional] |
| **lastSeenAt** | [**java.time.OffsetDateTime**](java.time.OffsetDateTime.md) | The latest answer in the window that repeats it |  [optional] |
| **ownSite** | **kotlin.Boolean** | A page of the brand&#39;s own site states it, so the fix is on that site |  [optional] |
| **factId** | **kotlin.Int** | The fact it contradicts (GET /fact_check/facts) |  [optional] |
| **appUrl** | **kotlin.String** | The finding&#39;s page in the app |  [optional] |


<a id="Topic"></a>
## Enum: topic
| Name | Value |
| ---- | ----- |
| topic | pricing, plans, product, policies, support, company, coverage, other |


<a id="Severity"></a>
## Enum: severity
| Name | Value |
| ---- | ----- |
| severity | high, medium, low |


<a id="Status"></a>
## Enum: status
| Name | Value |
| ---- | ----- |
| status | confirmed, partly_true, not_error |




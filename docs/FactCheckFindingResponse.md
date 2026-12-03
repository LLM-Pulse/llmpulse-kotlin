
# FactCheckFindingResponse

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **id** | **kotlin.Int** |  |  |
| **title** | **kotlin.String** | What the AI answers say |  |
| **topic** | [**inline**](#Topic) |  |  |
| **severity** | [**inline**](#Severity) |  |  |
| **status** | [**inline**](#Status) |  |  |
| **projectId** | **kotlin.Int** |  |  |
| **answers** | **kotlin.Int** | Answers in the window that repeat it |  |
| **share** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | Percentage of the answers checked in the window that repeat it, 0 to 100 |  |
| **models** | [**kotlin.collections.List&lt;FactCheckFindingResponseAllOfModels&gt;**](FactCheckFindingResponseAllOfModels.md) | Answers that repeat it per AI model, all time |  |
| **examples** | [**kotlin.collections.List&lt;FactCheckFindingResponseAllOfExamples&gt;**](FactCheckFindingResponseAllOfExamples.md) | The latest answers that repeat it, all time (at most 5) |  |
| **pages** | [**kotlin.collections.List&lt;FactCheckFindingResponseAllOfPages&gt;**](FactCheckFindingResponseAllOfPages.md) | Cited pages that state the error |  |
| **series** | [**kotlin.collections.List&lt;FactCheckSeriesPoint&gt;**](FactCheckSeriesPoint.md) | Share of the answers checked that repeat it, per tracking period |  |
| **truth** | **kotlin.String** | What is true, from the brand&#39;s facts |  [optional] |
| **fixedAt** | [**java.time.OffsetDateTime**](java.time.OffsetDateTime.md) | When someone marked the source of the error fixed |  [optional] |
| **factSheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  |  [optional] |
| **from** | [**java.time.LocalDate**](java.time.LocalDate.md) |  |  [optional] |
| **to** | [**java.time.LocalDate**](java.time.LocalDate.md) |  |  [optional] |
| **explanation** | **kotlin.String** | Why the claim is wrong |  [optional] |
| **evidenceQuote** | **kotlin.String** | What the brand&#39;s site says |  [optional] |
| **evidenceUrl** | **kotlin.String** |  |  [optional] |
| **outdated** | **kotlin.Boolean** | The claim was true once; the site has since changed |  [optional] |
| **firstSeenAt** | [**java.time.OffsetDateTime**](java.time.OffsetDateTime.md) |  |  [optional] |
| **lastSeenAt** | [**java.time.OffsetDateTime**](java.time.OffsetDateTime.md) |  |  [optional] |
| **ownSite** | **kotlin.Boolean** | A page of the brand&#39;s own site states it |  [optional] |
| **fact** | [**FactCheckFindingResponseAllOfFact**](FactCheckFindingResponseAllOfFact.md) |  |  [optional] |
| **pagesChecked** | **kotlin.Boolean** | False while the cited pages are still being read |  [optional] |
| **granularity** | **kotlin.String** | The tracking period of series: day, week or month; null for a not_error finding |  [optional] |
| **fixImpact** | [**FactCheckFindingResponseAllOfFixImpact**](FactCheckFindingResponseAllOfFixImpact.md) |  |  [optional] |
| **appUrl** | **kotlin.String** |  |  [optional] |
| **requestId** | **kotlin.String** |  |  [optional] |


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




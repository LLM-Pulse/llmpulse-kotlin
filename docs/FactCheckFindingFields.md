
# FactCheckFindingFields

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **id** | **kotlin.Int** |  |  |
| **title** | **kotlin.String** | What the AI answers say |  |
| **topic** | [**inline**](#Topic) |  |  |
| **severity** | [**inline**](#Severity) |  |  |
| **status** | [**inline**](#Status) |  |  |
| **truth** | **kotlin.String** | What is true, from the brand&#39;s facts |  [optional] |
| **fixedAt** | [**java.time.OffsetDateTime**](java.time.OffsetDateTime.md) | When someone marked the source of the error fixed |  [optional] |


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




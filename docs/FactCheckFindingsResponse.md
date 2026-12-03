
# FactCheckFindingsResponse

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **projectId** | **kotlin.Int** |  |  |
| **enabled** | **kotlin.Boolean** | Fact Check is on for the project. When false data is empty. |  |
| **total** | **kotlin.Int** |  |  |
| **&#x60;data&#x60;** | [**kotlin.collections.List&lt;FactCheckFindingsResponseDataInner&gt;**](FactCheckFindingsResponseDataInner.md) |  |  |
| **from** | [**java.time.LocalDate**](java.time.LocalDate.md) |  |  [optional] |
| **to** | [**java.time.LocalDate**](java.time.LocalDate.md) |  |  [optional] |
| **filters** | [**FactCheckFindingsResponseFilters**](FactCheckFindingsResponseFilters.md) |  |  [optional] |
| **page** | **kotlin.Int** |  |  [optional] |
| **perPage** | **kotlin.Int** |  |  [optional] |
| **requestId** | **kotlin.String** |  |  [optional] |




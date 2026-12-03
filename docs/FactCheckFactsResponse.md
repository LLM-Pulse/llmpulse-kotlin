
# FactCheckFactsResponse

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **projectId** | **kotlin.Int** |  |  |
| **enabled** | **kotlin.Boolean** | Fact Check is on for the project. When false data is empty. |  |
| **total** | **kotlin.Int** |  |  |
| **&#x60;data&#x60;** | [**kotlin.collections.List&lt;FactCheckFact&gt;**](FactCheckFact.md) |  |  |
| **factSheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  |  [optional] |
| **filters** | [**FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md) |  |  [optional] |
| **maxFacts** | **kotlin.Int** | The most facts that can be active at once |  [optional] |
| **factsStatus** | **kotlin.String** | idle, building, ready or failed, as in GET /fact_check/summary; null while Fact Check is off and for a fact sheet |  [optional] |
| **factsRefreshedAt** | [**java.time.OffsetDateTime**](java.time.OffsetDateTime.md) |  |  [optional] |
| **requestId** | **kotlin.String** |  |  [optional] |





# FactCheckSheet

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **id** | **kotlin.Int** | Pass it as fact_sheet_id to the other Fact Check endpoints |  |
| **name** | **kotlin.String** |  |  |
| **status** | [**inline**](#Status) | draft: checks nothing yet; active: checks answers; archived: replaced, ended or stopped, keeps its results |  |
| **checksFrom** | [**java.time.LocalDate**](java.time.LocalDate.md) | It checks answers from this day |  |
| **facts** | **kotlin.Int** | Accepted facts it checks answers against |  |
| **answersChecked** | **kotlin.Int** | Answers it checked to date |  |
| **errors** | **kotlin.Int** | Its confirmed errors |  |
| **period** | **kotlin.String** | The period its facts cover, such as 9M 2026; null when its facts are simply true now |  [optional] |
| **checksUntil** | [**java.time.LocalDate**](java.time.LocalDate.md) | The last day it checks answers, or null to check until another fact sheet replaces it |  [optional] |
| **collection** | [**FactCheckSheetCollection**](FactCheckSheetCollection.md) |  |  [optional] |
| **createdAt** | [**java.time.OffsetDateTime**](java.time.OffsetDateTime.md) |  |  [optional] |
| **appUrl** | **kotlin.String** | The fact sheet&#39;s results in the app |  [optional] |


<a id="Status"></a>
## Enum: status
| Name | Value |
| ---- | ----- |
| status | draft, active, archived |




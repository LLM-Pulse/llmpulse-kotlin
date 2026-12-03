
# FactCheckSummaryResponse

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **projectId** | **kotlin.Int** |  |  |
| **enabled** | **kotlin.Boolean** | Fact Check is on for the project. When false every count is zero. |  |
| **from** | [**java.time.LocalDate**](java.time.LocalDate.md) |  |  |
| **to** | [**java.time.LocalDate**](java.time.LocalDate.md) |  |  |
| **answersChecked** | **kotlin.Int** | Answers checked in the window |  |
| **accuracy** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | Percentage of checked answers with no confirmed error, 0 to 100. Null until an answer was checked. |  |
| **findings** | [**FactCheckSummaryResponseFindings**](FactCheckSummaryResponseFindings.md) |  |  |
| **accuracySeries** | [**kotlin.collections.List&lt;FactCheckSeriesPoint&gt;**](FactCheckSeriesPoint.md) | Accuracy per tracking period, only for periods with checked answers |  |
| **factSheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  |  [optional] |
| **model** | **kotlin.String** | The AI model the counts are narrowed to, or null for all |  [optional] |
| **factsStatus** | **kotlin.String** | The read of the brand&#39;s site: idle before the first read, building while it runs, ready once read, failed when the last read failed; null while Fact Check is off and for a fact sheet |  [optional] |
| **factsRefreshedAt** | [**java.time.OffsetDateTime**](java.time.OffsetDateTime.md) |  |  [optional] |
| **firstResultsAt** | [**java.time.OffsetDateTime**](java.time.OffsetDateTime.md) | When the first check against the website finished. Null until then, and for a fact sheet. |  [optional] |
| **firstCheck** | [**FactCheckSummaryResponseFirstCheck**](FactCheckSummaryResponseFirstCheck.md) |  |  [optional] |
| **answersWithError** | **kotlin.Int** | Checked answers holding at least one confirmed error |  [optional] |
| **answersWaiting** | **kotlin.Int** | Answers queued for a check, project-wide |  [optional] |
| **findingsVerifying** | **kotlin.Int** | Findings waiting for the second pass against the live site, project-wide |  [optional] |
| **pagesStatingErrors** | **kotlin.Int** | Cited pages that state a confirmed error seen in the window |  [optional] |
| **granularity** | **kotlin.String** | The tracking period of accuracy_series: day, week or month, from the account tracking cadence; null while Fact Check is off |  [optional] |
| **appUrl** | **kotlin.String** | The Fact Check page in the app |  [optional] |
| **requestId** | **kotlin.String** |  |  [optional] |




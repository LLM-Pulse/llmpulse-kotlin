
# FactCheckFindingResponseAllOfPages

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **url** | **kotlin.String** |  |  [optional] |
| **domain** | **kotlin.String** |  |  [optional] |
| **title** | **kotlin.String** |  |  [optional] |
| **ownership** | [**inline**](#Ownership) |  |  [optional] |
| **verdict** | [**inline**](#Verdict) | states_wrong: the page states the error; both: it states the error and the truth |  [optional] |
| **citedIn** | **kotlin.Int** | Answers that cite the page next to the error |  [optional] |
| **quote** | **kotlin.String** |  |  [optional] |
| **action** | [**inline**](#Action) |  |  [optional] |


<a id="Ownership"></a>
## Enum: ownership
| Name | Value |
| ---- | ----- |
| ownership | owned, competitor, third_party |


<a id="Verdict"></a>
## Enum: verdict
| Name | Value |
| ---- | ----- |
| verdict | states_wrong, both |


<a id="Action"></a>
## Enum: action
| Name | Value |
| ---- | ----- |
| action | update_page, request_correction, publish_correction |




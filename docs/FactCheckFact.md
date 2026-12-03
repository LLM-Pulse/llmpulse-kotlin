
# FactCheckFact

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **id** | **kotlin.Int** |  |  |
| **statement** | **kotlin.String** |  |  |
| **topic** | [**inline**](#Topic) |  |  |
| **status** | **kotlin.String** | active (in use), conflict (waiting for the team to pick a side), off (turned off by the team); a finding&#39;s fact may also be superseded or rejected |  |
| **origin** | [**inline**](#Origin) | site or verification: read from the brand&#39;s website; customer_choice, customer_edit, manual: set by the brand&#39;s team |  |
| **team** | **kotlin.Boolean** | Set by the brand&#39;s team rather than read from the site |  |
| **period** | **kotlin.String** | The period a fact sheet&#39;s figure covers, such as 9M 2026 or FY 2025; null for a fact that is simply true now and for every fact read from the website |  [optional] |
| **sourceUrl** | **kotlin.String** |  |  [optional] |
| **observedOn** | [**java.time.LocalDate**](java.time.LocalDate.md) | When the site was read for it |  [optional] |
| **originalStatement** | **kotlin.String** | The site&#39;s wording, when the team reworded the fact |  [optional] |
| **conflictKey** | **kotlin.String** | Groups a conflict&#39;s options (the team&#39;s fact and what the site says against it) |  [optional] |


<a id="Topic"></a>
## Enum: topic
| Name | Value |
| ---- | ----- |
| topic | pricing, plans, product, policies, support, company, coverage, other |


<a id="Origin"></a>
## Enum: origin
| Name | Value |
| ---- | ----- |
| origin | site, verification, customer_choice, customer_edit, manual |




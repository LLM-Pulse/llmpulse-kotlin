
# PromptsCreateRequest

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **projectId** | **kotlin.Int** |  |  |
| **prompts** | **kotlin.collections.List&lt;kotlin.String&gt;** | Prompt texts (max 100). Each can be up to 2,000 bytes of UTF-8 text (about 2,000 characters in English, fewer with accented letters or non-Latin scripts). A new prompt over that returns ERR_INVALID_PARAM with error.meta.reason prompt_too_long and creates none of the batch; a text the project already tracks still comes back as exists. |  |
| **countryCode** | **kotlin.String** |  |  |
| **languageCode** | **kotlin.String** |  |  |
| **locationIds** | **kotlin.collections.List&lt;kotlin.Int&gt;** | Optional saved tracking location IDs (same country_code as the request) to create prompts for. Each prompt text is created once per target. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE. |  [optional] |
| **includeCountry** | **kotlin.Boolean** | When location_ids is given, whether to also create the country-level prompt without a location (defaults to true). Set false to create prompts only for the selected location_ids. |  [optional] |




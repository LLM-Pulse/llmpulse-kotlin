
# PromptsImportRequestRowsInner

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **prompt** | **kotlin.String** | The prompt text, up to 2,000 bytes of UTF-8 text (about 2,000 characters in English, fewer with accented letters or non-Latin scripts). A longer new prompt skips the row, which comes back in row_errors; a row matching a prompt the project already tracks counts as a duplicate |  |
| **countryCode** | **kotlin.String** | ISO 3166-1 alpha-2 code or country name (default the project country) |  [optional] |
| **languageCode** | **kotlin.String** | ISO language code or language name (default the project language) |  [optional] |
| **locationId** | **kotlin.Int** | Optional saved tracking location ID in this project (must match the row&#39;s country_code). Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE. |  [optional] |
| **tags** | **kotlin.collections.List&lt;kotlin.String&gt;** | Tag names for this prompt, created when missing |  [optional] |





# PromptRecord

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **id** | **kotlin.Int** |  |  |
| **promptText** | **kotlin.String** |  |  |
| **collectionId** | **kotlin.Int** | Primary tag, when the prompt has one |  |
| **collectionIds** | **kotlin.collections.List&lt;kotlin.Int&gt;** | Every tag the prompt belongs to |  |
| **tags** | [**kotlin.collections.List&lt;TagRef&gt;**](TagRef.md) |  |  |
| **countryCode** | **kotlin.String** |  |  |
| **languageCode** | **kotlin.String** |  |  |
| **promptType** | **kotlin.String** | Search intent: informational, navigational, commercial or transactional. Null until the prompt is classified |  |
| **brandKind** | **kotlin.String** | Brand focus: brand, brand_other or non_brand. Null until the prompt is classified |  |
| **lastExecutedAt** | [**java.time.OffsetDateTime**](java.time.OffsetDateTime.md) | Null until the prompt has run |  |
| **tracked** | **kotlin.Boolean** | Whether scheduled runs include this prompt. False when its project is paused or beyond the plan&#39;s project limit, when the prompt is beyond the plan&#39;s prompt limit (the oldest prompts up to the limit run), or while a located prompt is waiting for location tracking rollout |  |
| **untrackedReason** | **kotlin.String** | Why tracked is false: pitch_project, paused, project_limit, prompt_limit or location_pending. Null when tracked |  |
| **appUrl** | [**java.net.URI**](java.net.URI.md) | Opens this prompt in the app. The link names its project, so it opens there for any user with access to that project |  |
| **location** | [**TrackingLocation**](TrackingLocation.md) |  |  [optional] |
| **locationId** | **kotlin.Int** | Saved tracking location ID, or null for country-level prompts |  [optional] |
| **locationLabel** | **kotlin.String** | Saved tracking location label, or null for country-level prompts |  [optional] |
| **locationKind** | **kotlin.String** | Saved tracking location kind (city, neighborhood or point), or null for country-level prompts |  [optional] |




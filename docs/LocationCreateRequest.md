
# LocationCreateRequest

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **projectId** | **kotlin.Int** |  |  |
| **query** | **kotlin.String** | City name to resolve when an unambiguous match exists (alternative to latitude and longitude) |  [optional] |
| **label** | **kotlin.String** | Display label unique within the project (required when creating from coordinates; optional override when creating from query) |  [optional] |
| **kind** | [**inline**](#Kind) | Location precision. Only city (~10 km) can be created; defaults to city |  [optional] |
| **latitude** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | Latitude in decimal degrees (-90 to 90). Required when query is omitted |  [optional] |
| **longitude** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | Longitude in decimal degrees (-180 to 180). Required when query is omitted |  [optional] |
| **countryCode** | **kotlin.String** | ISO 3166-1 alpha-2 country code (defaults to the project country when creating from coordinates; narrows matches when creating from query) |  [optional] |
| **region** | **kotlin.String** | Optional state, province or region name |  [optional] |
| **city** | **kotlin.String** | Optional city name |  [optional] |
| **district** | **kotlin.String** | Optional district or neighborhood name (not stored for a city) |  [optional] |
| **postalCode** | **kotlin.String** | Optional postal code (not stored for a city) |  [optional] |
| **timezone** | **kotlin.String** | Optional IANA timezone identifier (e.g. America/New_York) |  [optional] |


<a id="Kind"></a>
## Enum: kind
| Name | Value |
| ---- | ----- |
| kind | city |




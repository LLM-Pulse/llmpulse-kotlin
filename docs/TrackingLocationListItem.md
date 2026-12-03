
# TrackingLocationListItem

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **id** | **kotlin.Int** |  |  |
| **label** | **kotlin.String** | Display label unique within the project |  |
| **kind** | [**inline**](#Kind) | Location precision: city (~10 km), neighborhood (~1.5 km) or point (~300 m) |  |
| **latitude** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | Latitude in decimal degrees (-90 to 90), rounded to 6 decimal places |  |
| **longitude** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | Longitude in decimal degrees (-180 to 180), rounded to 6 decimal places |  |
| **radiusM** | **kotlin.Int** | Radius in meters implied by kind (10000 for city, 1500 for neighborhood, 300 for point) |  |
| **countryCode** | **kotlin.String** | ISO 3166-1 alpha-2 country code |  |
| **region** | **kotlin.String** | State, province or region name |  |
| **city** | **kotlin.String** | City name |  |
| **district** | **kotlin.String** | District or neighborhood name |  |
| **postalCode** | **kotlin.String** | Postal code |  |
| **timezone** | **kotlin.String** | IANA timezone identifier (e.g. Europe/Madrid) |  |
| **promptsCount** | **kotlin.Int** | Active prompts attached to this location |  |


<a id="Kind"></a>
## Enum: kind
| Name | Value |
| ---- | ----- |
| kind | city, neighborhood, point |




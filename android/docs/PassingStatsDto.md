
# PassingStatsDto

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **playerName** | **kotlin.String** |  |  |
| **jerseyNumber** | [**java.math.BigDecimal**](java.math.BigDecimal.md) |  |  |
| **playerId** | **kotlin.String** |  |  |
| **completions** | [**java.math.BigDecimal**](java.math.BigDecimal.md) |  |  |
| **attempts** | [**java.math.BigDecimal**](java.math.BigDecimal.md) |  |  |
| **yards** | [**java.math.BigDecimal**](java.math.BigDecimal.md) |  |  |
| **avg** | [**java.math.BigDecimal**](java.math.BigDecimal.md) |  |  |
| **touchdowns** | [**java.math.BigDecimal**](java.math.BigDecimal.md) |  |  |
| **interceptions** | [**java.math.BigDecimal**](java.math.BigDecimal.md) |  |  |
| **sacks** | [**java.math.BigDecimal**](java.math.BigDecimal.md) |  |  |
| **sackYardsLost** | [**java.math.BigDecimal**](java.math.BigDecimal.md) |  |  |
| **rosterPlayer** | [**BoxScoreRosterPlayerDto**](BoxScoreRosterPlayerDto.md) | The game roster player of the row&#39;s team and jersey; null when none matches. Only on the tenant and superadmin box score routes |  [optional] |
| **qbr** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | ESPN QBR — null when not supplied |  [optional] |
| **passerRating** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | NFL passer rating |  [optional] |




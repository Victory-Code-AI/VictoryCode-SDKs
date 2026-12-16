
# DefenseStatsDto

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **playerName** | **kotlin.String** |  |  |
| **jerseyNumber** | [**java.math.BigDecimal**](java.math.BigDecimal.md) |  |  |
| **playerId** | **kotlin.String** |  |  |
| **totalTackles** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | TOT — solo + assisted tackles combined |  |
| **soloTackles** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | SOLO tackles |  |
| **sacks** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | SACKS — may be fractional (0.5 for shared sack) |  |
| **tacklesForLoss** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | TFL — tackles for loss |  |
| **passesDefended** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | PD — passes defended |  |
| **qbHits** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | QB HTS — quarterback hits |  |
| **defensiveTouchdowns** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | TD — defensive touchdowns (pick-six, fumble return) |  |
| **rosterPlayer** | [**BoxScoreRosterPlayerDto**](BoxScoreRosterPlayerDto.md) | The game roster player of the row&#39;s team and jersey; null when none matches. Only on the tenant and superadmin box score routes |  [optional] |





# KickingStatsDto

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **playerName** | **kotlin.String** |  |  |
| **jerseyNumber** | [**java.math.BigDecimal**](java.math.BigDecimal.md) |  |  |
| **playerId** | **kotlin.String** |  |  |
| **fieldGoalsAttempted** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | FG attempts |  |
| **fieldGoalsMade** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | FG made |  |
| **fieldGoalPct** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | PCT — (made / attempted) × 100 |  |
| **longFieldGoal** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | LONG — longest made field goal in yards |  |
| **extraPointsAttempted** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | XP attempts |  |
| **extraPointsMade** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | XP made |  |
| **totalPoints** | [**java.math.BigDecimal**](java.math.BigDecimal.md) | PTS — (FGM×3) + (XPM×1) + (2PC×2) |  |
| **rosterPlayer** | [**BoxScoreRosterPlayerDto**](BoxScoreRosterPlayerDto.md) | The game roster player of the row&#39;s team and jersey; null when none matches. Only on the tenant and superadmin box score routes |  [optional] |




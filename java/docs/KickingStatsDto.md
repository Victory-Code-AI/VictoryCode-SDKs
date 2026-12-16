

# KickingStatsDto


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**playerName** | **String** |  |  |
|**jerseyNumber** | **BigDecimal** |  |  |
|**playerId** | **String** |  |  |
|**rosterPlayer** | [**BoxScoreRosterPlayerDto**](BoxScoreRosterPlayerDto.md) | The game roster player of the row&#39;s team and jersey; null when none matches. Only on the tenant and superadmin box score routes |  [optional] |
|**fieldGoalsAttempted** | **BigDecimal** | FG attempts |  |
|**fieldGoalsMade** | **BigDecimal** | FG made |  |
|**fieldGoalPct** | **BigDecimal** | PCT — (made / attempted) × 100 |  |
|**longFieldGoal** | **BigDecimal** | LONG — longest made field goal in yards |  |
|**extraPointsAttempted** | **BigDecimal** | XP attempts |  |
|**extraPointsMade** | **BigDecimal** | XP made |  |
|**totalPoints** | **BigDecimal** | PTS — (FGM×3) + (XPM×1) + (2PC×2) |  |




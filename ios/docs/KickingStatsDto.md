# KickingStatsDto

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**playerName** | **String** |  | 
**jerseyNumber** | **Double** |  | 
**playerId** | **String** |  | 
**rosterPlayer** | [**BoxScoreRosterPlayerDto**](BoxScoreRosterPlayerDto.md) | The game roster player of the row&#39;s team and jersey; null when none matches. Only on the tenant and superadmin box score routes | [optional] 
**fieldGoalsAttempted** | **Double** | FG attempts | 
**fieldGoalsMade** | **Double** | FG made | 
**fieldGoalPct** | **Double** | PCT — (made / attempted) × 100 | 
**longFieldGoal** | **Double** | LONG — longest made field goal in yards | 
**extraPointsAttempted** | **Double** | XP attempts | 
**extraPointsMade** | **Double** | XP made | 
**totalPoints** | **Double** | PTS — (FGM×3) + (XPM×1) + (2PC×2) | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



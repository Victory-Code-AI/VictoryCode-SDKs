# DefenseStatsDto

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**playerName** | **String** |  | 
**jerseyNumber** | **Double** |  | 
**playerId** | **String** |  | 
**rosterPlayer** | [**BoxScoreRosterPlayerDto**](BoxScoreRosterPlayerDto.md) | The game roster player of the row&#39;s team and jersey; null when none matches. Only on the tenant and superadmin box score routes | [optional] 
**totalTackles** | **Double** | TOT — solo + assisted tackles combined | 
**soloTackles** | **Double** | SOLO tackles | 
**sacks** | **Double** | SACKS — may be fractional (0.5 for shared sack) | 
**tacklesForLoss** | **Double** | TFL — tackles for loss | 
**passesDefended** | **Double** | PD — passes defended | 
**qbHits** | **Double** | QB HTS — quarterback hits | 
**defensiveTouchdowns** | **Double** | TD — defensive touchdowns (pick-six, fumble return) | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)





# DefenseStatsDto


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**playerName** | **String** |  |  |
|**jerseyNumber** | **BigDecimal** |  |  |
|**playerId** | **String** |  |  |
|**rosterPlayer** | [**BoxScoreRosterPlayerDto**](BoxScoreRosterPlayerDto.md) | The game roster player of the row&#39;s team and jersey; null when none matches. Only on the tenant and superadmin box score routes |  [optional] |
|**totalTackles** | **BigDecimal** | TOT — solo + assisted tackles combined |  |
|**soloTackles** | **BigDecimal** | SOLO tackles |  |
|**sacks** | **BigDecimal** | SACKS — may be fractional (0.5 for shared sack) |  |
|**tacklesForLoss** | **BigDecimal** | TFL — tackles for loss |  |
|**passesDefended** | **BigDecimal** | PD — passes defended |  |
|**qbHits** | **BigDecimal** | QB HTS — quarterback hits |  |
|**defensiveTouchdowns** | **BigDecimal** | TD — defensive touchdowns (pick-six, fumble return) |  |




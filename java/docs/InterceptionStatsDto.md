

# InterceptionStatsDto


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**playerName** | **String** |  |  |
|**jerseyNumber** | **BigDecimal** |  |  |
|**playerId** | **String** |  |  |
|**rosterPlayer** | [**BoxScoreRosterPlayerDto**](BoxScoreRosterPlayerDto.md) | The game roster player of the row&#39;s team and jersey; null when none matches. Only on the tenant and superadmin box score routes |  [optional] |
|**interceptions** | **BigDecimal** | INT — number of interceptions |  |
|**yards** | **BigDecimal** | YDS — return yards after interception |  |
|**touchdowns** | **BigDecimal** | TD — pick-six touchdowns |  |




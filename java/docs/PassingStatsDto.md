

# PassingStatsDto


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**playerName** | **String** |  |  |
|**jerseyNumber** | **BigDecimal** |  |  |
|**playerId** | **String** |  |  |
|**rosterPlayer** | [**BoxScoreRosterPlayerDto**](BoxScoreRosterPlayerDto.md) | The game roster player of the row&#39;s team and jersey; null when none matches. Only on the tenant and superadmin box score routes |  [optional] |
|**completions** | **BigDecimal** |  |  |
|**attempts** | **BigDecimal** |  |  |
|**yards** | **BigDecimal** |  |  |
|**avg** | **BigDecimal** |  |  |
|**touchdowns** | **BigDecimal** |  |  |
|**interceptions** | **BigDecimal** |  |  |
|**sacks** | **BigDecimal** |  |  |
|**sackYardsLost** | **BigDecimal** |  |  |
|**qbr** | **BigDecimal** | ESPN QBR — null when not supplied |  [optional] |
|**passerRating** | **BigDecimal** | NFL passer rating |  [optional] |




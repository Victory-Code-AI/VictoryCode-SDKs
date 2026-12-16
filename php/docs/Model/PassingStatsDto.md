# PassingStatsDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**player_name** | **string** |  |
**jersey_number** | **float** |  |
**player_id** | **string** |  |
**roster_player** | [**\VictoryCode\SDK\Model\BoxScoreRosterPlayerDto**](BoxScoreRosterPlayerDto.md) | The game roster player of the row&#39;s team and jersey; null when none matches. Only on the tenant and superadmin box score routes | [optional]
**completions** | **float** |  |
**attempts** | **float** |  |
**yards** | **float** |  |
**avg** | **float** |  |
**touchdowns** | **float** |  |
**interceptions** | **float** |  |
**sacks** | **float** |  |
**sack_yards_lost** | **float** |  |
**qbr** | **float** | ESPN QBR — null when not supplied | [optional]
**passer_rating** | **float** | NFL passer rating | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

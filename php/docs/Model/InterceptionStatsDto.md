# InterceptionStatsDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**player_name** | **string** |  |
**jersey_number** | **float** |  |
**player_id** | **string** |  |
**roster_player** | [**\VictoryCode\SDK\Model\BoxScoreRosterPlayerDto**](BoxScoreRosterPlayerDto.md) | The game roster player of the row&#39;s team and jersey; null when none matches. Only on the tenant and superadmin box score routes | [optional]
**interceptions** | **float** | INT — number of interceptions |
**yards** | **float** | YDS — return yards after interception |
**touchdowns** | **float** | TD — pick-six touchdowns |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

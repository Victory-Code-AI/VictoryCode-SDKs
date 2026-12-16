# DefenseStatsDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**player_name** | **string** |  |
**jersey_number** | **float** |  |
**player_id** | **string** |  |
**roster_player** | [**\VictoryCode\SDK\Model\BoxScoreRosterPlayerDto**](BoxScoreRosterPlayerDto.md) | The game roster player of the row&#39;s team and jersey; null when none matches. Only on the tenant and superadmin box score routes | [optional]
**total_tackles** | **float** | TOT — solo + assisted tackles combined |
**solo_tackles** | **float** | SOLO tackles |
**sacks** | **float** | SACKS — may be fractional (0.5 for shared sack) |
**tackles_for_loss** | **float** | TFL — tackles for loss |
**passes_defended** | **float** | PD — passes defended |
**qb_hits** | **float** | QB HTS — quarterback hits |
**defensive_touchdowns** | **float** | TD — defensive touchdowns (pick-six, fumble return) |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

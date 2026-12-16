# KickingStatsDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**player_name** | **string** |  |
**jersey_number** | **float** |  |
**player_id** | **string** |  |
**roster_player** | [**\VictoryCode\SDK\Model\BoxScoreRosterPlayerDto**](BoxScoreRosterPlayerDto.md) | The game roster player of the row&#39;s team and jersey; null when none matches. Only on the tenant and superadmin box score routes | [optional]
**field_goals_attempted** | **float** | FG attempts |
**field_goals_made** | **float** | FG made |
**field_goal_pct** | **float** | PCT — (made / attempted) × 100 |
**long_field_goal** | **float** | LONG — longest made field goal in yards |
**extra_points_attempted** | **float** | XP attempts |
**extra_points_made** | **float** | XP made |
**total_points** | **float** | PTS — (FGM×3) + (XPM×1) + (2PC×2) |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

# BoxScoreRosterPlayerDto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**library_player_id** | **str** |  | 
**full_name** | **str** |  | 
**profile_pic** | **str** |  | 
**position** | **str** |  | 

## Example

```python
from victorycode_sdk.models.box_score_roster_player_dto import BoxScoreRosterPlayerDto

# TODO update the JSON string below
json = "{}"
# create an instance of BoxScoreRosterPlayerDto from a JSON string
box_score_roster_player_dto_instance = BoxScoreRosterPlayerDto.from_json(json)
# print the JSON string representation of the object
print(BoxScoreRosterPlayerDto.to_json())

# convert the object into a dict
box_score_roster_player_dto_dict = box_score_roster_player_dto_instance.to_dict()
# create an instance of BoxScoreRosterPlayerDto from a dict
box_score_roster_player_dto_from_dict = BoxScoreRosterPlayerDto.from_dict(box_score_roster_player_dto_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



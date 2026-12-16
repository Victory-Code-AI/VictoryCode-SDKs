
# InterceptionStatsDto


## Properties

Name | Type
------------ | -------------
`playerName` | string
`jerseyNumber` | number
`playerId` | string
`rosterPlayer` | [BoxScoreRosterPlayerDto](BoxScoreRosterPlayerDto.md)
`interceptions` | number
`yards` | number
`touchdowns` | number

## Example

```typescript
import type { InterceptionStatsDto } from '@victorycode/sdk'

// TODO: Update the object below with actual values
const example = {
  "playerName": Darius Slay,
  "jerseyNumber": 2,
  "playerId": db2,
  "rosterPlayer": null,
  "interceptions": 1,
  "yards": 16,
  "touchdowns": 0,
} satisfies InterceptionStatsDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as InterceptionStatsDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



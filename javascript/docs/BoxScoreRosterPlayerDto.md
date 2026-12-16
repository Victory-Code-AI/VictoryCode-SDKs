
# BoxScoreRosterPlayerDto


## Properties

Name | Type
------------ | -------------
`libraryPlayerId` | string
`fullName` | string
`profilePic` | string
`position` | string

## Example

```typescript
import type { BoxScoreRosterPlayerDto } from '@victorycode/sdk'

// TODO: Update the object below with actual values
const example = {
  "libraryPlayerId": 69c2b97794074e4cb18028a5,
  "fullName": John Smith,
  "profilePic": https://cdn.example.com/tenant/USERS/1700000000000-photo.png,
  "position": QB,
} satisfies BoxScoreRosterPlayerDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as BoxScoreRosterPlayerDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



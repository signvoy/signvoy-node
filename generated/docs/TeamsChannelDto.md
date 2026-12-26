
# TeamsChannelDto


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`membershipType` | string

## Example

```typescript
import type { TeamsChannelDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "membershipType": null,
} satisfies TeamsChannelDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TeamsChannelDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



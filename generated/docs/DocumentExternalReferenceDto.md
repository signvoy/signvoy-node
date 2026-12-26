
# DocumentExternalReferenceDto


## Properties

Name | Type
------------ | -------------
`source` | string
`accountId` | string
`objectType` | string
`objectId` | string

## Example

```typescript
import type { DocumentExternalReferenceDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "source": hubspot,
  "accountId": 1234567,
  "objectType": deal,
  "objectId": 9876543210,
} satisfies DocumentExternalReferenceDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DocumentExternalReferenceDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



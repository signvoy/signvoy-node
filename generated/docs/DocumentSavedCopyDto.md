
# DocumentSavedCopyDto


## Properties

Name | Type
------------ | -------------
`provider` | string
`providerLabel` | string
`url` | string
`savedAt` | Date

## Example

```typescript
import type { DocumentSavedCopyDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "provider": null,
  "providerLabel": null,
  "url": null,
  "savedAt": null,
} satisfies DocumentSavedCopyDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DocumentSavedCopyDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



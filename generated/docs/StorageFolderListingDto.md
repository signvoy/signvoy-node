
# StorageFolderListingDto


## Properties

Name | Type
------------ | -------------
`folders` | [Array&lt;StorageFolderDto&gt;](StorageFolderDto.md)
`nextCursor` | string

## Example

```typescript
import type { StorageFolderListingDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "folders": null,
  "nextCursor": null,
} satisfies StorageFolderListingDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StorageFolderListingDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



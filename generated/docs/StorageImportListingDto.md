
# StorageImportListingDto


## Properties

Name | Type
------------ | -------------
`entries` | [Array&lt;StorageImportEntryDto&gt;](StorageImportEntryDto.md)
`nextCursor` | string

## Example

```typescript
import type { StorageImportListingDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "entries": null,
  "nextCursor": null,
} satisfies StorageImportListingDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StorageImportListingDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



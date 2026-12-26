
# StorageImportEntryDto


## Properties

Name | Type
------------ | -------------
`id` | string
`kind` | string
`name` | string
`size` | number
`modifiedAt` | Date

## Example

```typescript
import type { StorageImportEntryDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "kind": null,
  "name": null,
  "size": null,
  "modifiedAt": null,
} satisfies StorageImportEntryDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StorageImportEntryDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



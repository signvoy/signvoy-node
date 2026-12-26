
# StorageImportSourceDto


## Properties

Name | Type
------------ | -------------
`provider` | string
`accountLabel` | string
`mode` | string
`status` | string

## Example

```typescript
import type { StorageImportSourceDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "provider": null,
  "accountLabel": null,
  "mode": null,
  "status": null,
} satisfies StorageImportSourceDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StorageImportSourceDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



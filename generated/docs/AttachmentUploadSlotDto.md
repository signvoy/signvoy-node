
# AttachmentUploadSlotDto


## Properties

Name | Type
------------ | -------------
`attachment` | [AttachmentDto](AttachmentDto.md)
`uploadUrl` | string
`uploadMethod` | string
`uploadHeaders` | { [key: string]: string; }
`expiresAt` | Date

## Example

```typescript
import type { AttachmentUploadSlotDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "attachment": null,
  "uploadUrl": null,
  "uploadMethod": null,
  "uploadHeaders": {"Content-Type":"application/pdf"},
  "expiresAt": null,
} satisfies AttachmentUploadSlotDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AttachmentUploadSlotDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



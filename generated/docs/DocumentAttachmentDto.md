
# DocumentAttachmentDto


## Properties

Name | Type
------------ | -------------
`id` | string
`fieldId` | string
`name` | string
`size` | number
`contentType` | string
`sha256` | string
`status` | string
`createdAt` | Date
`confirmedAt` | Date
`documentRecipientId` | string
`recipientName` | string
`recipientEmail` | string
`fieldKey` | string
`fieldLabel` | string

## Example

```typescript
import type { DocumentAttachmentDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "fieldId": null,
  "name": utility-bill.pdf,
  "size": 482133,
  "contentType": application/pdf,
  "sha256": null,
  "status": null,
  "createdAt": null,
  "confirmedAt": null,
  "documentRecipientId": null,
  "recipientName": null,
  "recipientEmail": null,
  "fieldKey": null,
  "fieldLabel": null,
} satisfies DocumentAttachmentDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DocumentAttachmentDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



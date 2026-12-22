
# DocumentAttachmentsDto


## Properties

Name | Type
------------ | -------------
`hasAttachmentFields` | boolean
`attachments` | [Array&lt;DocumentAttachmentDto&gt;](DocumentAttachmentDto.md)

## Example

```typescript
import type { DocumentAttachmentsDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "hasAttachmentFields": null,
  "attachments": null,
} satisfies DocumentAttachmentsDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DocumentAttachmentsDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



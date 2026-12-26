
# EmbedSessionResponseDto


## Properties

Name | Type
------------ | -------------
`url` | string
`expiresAt` | Date
`documentId` | string
`documentRecipientId` | string
`origin` | string

## Example

```typescript
import type { EmbedSessionResponseDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "url": https://signvoy.com/sign/abc123?embed=v1.eyJvIjoiaHR0cHM6Ly9hcHAuZXhhbXBsZS5jb20ifQ.c2lnbmF0dXJl,
  "expiresAt": null,
  "documentId": null,
  "documentRecipientId": null,
  "origin": https://app.example.com,
} satisfies EmbedSessionResponseDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as EmbedSessionResponseDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



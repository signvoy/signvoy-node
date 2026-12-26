
# SignerVerificationSendResultDto


## Properties

Name | Type
------------ | -------------
`expiresAt` | Date
`resendAvailableAt` | Date
`maskedEmail` | string

## Example

```typescript
import type { SignerVerificationSendResultDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "expiresAt": null,
  "resendAvailableAt": null,
  "maskedEmail": j•••@e••••••.com,
} satisfies SignerVerificationSendResultDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SignerVerificationSendResultDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



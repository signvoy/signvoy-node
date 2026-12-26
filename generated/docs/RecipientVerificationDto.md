
# RecipientVerificationDto


## Properties

Name | Type
------------ | -------------
`method` | string
`locked` | boolean
`needsSenderReset` | boolean
`verifiedAt` | number

## Example

```typescript
import type { RecipientVerificationDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "method": null,
  "locked": null,
  "needsSenderReset": null,
  "verifiedAt": null,
} satisfies RecipientVerificationDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RecipientVerificationDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



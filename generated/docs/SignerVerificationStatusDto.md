
# SignerVerificationStatusDto


## Properties

Name | Type
------------ | -------------
`required` | boolean
`verified` | boolean
`method` | string
`maskedEmail` | string
`locked` | boolean
`lockedUntil` | Date
`attemptsRemaining` | number

## Example

```typescript
import type { SignerVerificationStatusDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "required": null,
  "verified": null,
  "method": null,
  "maskedEmail": j•••@e••••••.com,
  "locked": null,
  "lockedUntil": null,
  "attemptsRemaining": null,
} satisfies SignerVerificationStatusDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SignerVerificationStatusDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



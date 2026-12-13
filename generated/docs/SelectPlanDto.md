
# SelectPlanDto


## Properties

Name | Type
------------ | -------------
`plan` | string
`interval` | string
`seats` | number
`affiliateReferral` | string

## Example

```typescript
import type { SelectPlanDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "plan": pro,
  "interval": month,
  "seats": 10,
  "affiliateReferral": null,
} satisfies SelectPlanDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SelectPlanDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



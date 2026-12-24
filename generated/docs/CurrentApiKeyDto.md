
# CurrentApiKeyDto


## Properties

Name | Type
------------ | -------------
`keyId` | string
`keyName` | string
`workspaceId` | string
`workspaceName` | string
`scopes` | Array&lt;string&gt;

## Example

```typescript
import type { CurrentApiKeyDto } from '@signvoy/node'

// TODO: Update the object below with actual values
const example = {
  "keyId": null,
  "keyName": null,
  "workspaceId": null,
  "workspaceName": null,
  "scopes": null,
} satisfies CurrentApiKeyDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CurrentApiKeyDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



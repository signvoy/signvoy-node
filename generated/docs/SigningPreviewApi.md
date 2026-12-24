# SigningPreviewApi

All URIs are relative to *https://api.signvoy.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**signingPreviewFlatten**](SigningPreviewApi.md#signingpreviewflatten) | **POST** /v1/signing-preview/flatten | Flatten preview entries onto a draft PDF |



## signingPreviewFlatten

> signingPreviewFlatten()

Flatten preview entries onto a draft PDF

Returns the PDF a later recipient would see, given a draft PDF, its template content and the values entered for earlier signers. Stateless: nothing is stored.

### Example

```ts
import {
  Configuration,
  SigningPreviewApi,
} from '@signvoy/node';
import type { SigningPreviewFlattenRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // To configure API key authorization: workspace-id
    apiKey: "YOUR API KEY",
  });
  const api = new SigningPreviewApi(config);

  try {
    const data = await api.signingPreviewFlatten();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

`void` (Empty response body)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [workspace-id](../README.md#workspace-id)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The flattened PDF, base64-encoded. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


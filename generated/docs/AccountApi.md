# AccountApi

All URIs are relative to *https://api.signvoy.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**personalStorageConnect**](AccountApi.md#personalstorageconnect) | **POST** /v1/users/me/storage-connections/{provider}/connect | Start connecting your own storage account |
| [**personalStorageDisconnect**](AccountApi.md#personalstoragedisconnect) | **DELETE** /v1/users/me/storage-connections/{provider} | Disconnect your storage account |
| [**personalStorageList**](AccountApi.md#personalstoragelist) | **GET** /v1/users/me/storage-connections | List your storage connections |



## personalStorageConnect

> StartIntegrationConnectResponseDto personalStorageConnect(provider, startPersonalStorageConnectDto)

Start connecting your own storage account

Returns the provider consent URL, asking for read-only access where the provider has it. Connecting again replaces the account connected before. Signed-in users only; API keys get 403.

### Example

```ts
import {
  Configuration,
  AccountApi,
} from '@signvoy/node';
import type { PersonalStorageConnectRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AccountApi(config);

  const body = {
    // 'google_drive' | 'onedrive' | 'dropbox' | 'box'
    provider: provider_example,
    // StartPersonalStorageConnectDto
    startPersonalStorageConnectDto: ...,
  } satisfies PersonalStorageConnectRequest;

  try {
    const data = await api.personalStorageConnect(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `google_drive`, `onedrive`, `dropbox`, `box` |  | [Defaults to `undefined`] [Enum: google_drive, onedrive, dropbox, box] |
| **startPersonalStorageConnectDto** | [StartPersonalStorageConnectDto](StartPersonalStorageConnectDto.md) |  | |

### Return type

[**StartIntegrationConnectResponseDto**](StartIntegrationConnectResponseDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **400** | Not a storage provider, or not configured on this server |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## personalStorageDisconnect

> personalStorageDisconnect(provider)

Disconnect your storage account

Deletes the stored tokens and, where the provider allows it, withdraws Signvoy\&#39;s access there. Succeeds when nothing was connected.

### Example

```ts
import {
  Configuration,
  AccountApi,
} from '@signvoy/node';
import type { PersonalStorageDisconnectRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AccountApi(config);

  const body = {
    // 'google_drive' | 'onedrive' | 'dropbox' | 'box'
    provider: provider_example,
  } satisfies PersonalStorageDisconnectRequest;

  try {
    const data = await api.personalStorageDisconnect(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `google_drive`, `onedrive`, `dropbox`, `box` |  | [Defaults to `undefined`] [Enum: google_drive, onedrive, dropbox, box] |

### Return type

`void` (Empty response body)

### Authorization

[clerk-jwt](../README.md#clerk-jwt)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Disconnected |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## personalStorageList

> Array&lt;PersonalStorageConnectionDto&gt; personalStorageList()

List your storage connections

One entry per storage provider a PDF can be imported from, in a fixed order, connected or not. Signed-in users only; API keys get 403.

### Example

```ts
import {
  Configuration,
  AccountApi,
} from '@signvoy/node';
import type { PersonalStorageListRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AccountApi(config);

  try {
    const data = await api.personalStorageList();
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

[**Array&lt;PersonalStorageConnectionDto&gt;**](PersonalStorageConnectionDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


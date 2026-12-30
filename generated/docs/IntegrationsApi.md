# IntegrationsApi

All URIs are relative to *https://api.signvoy.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**integrationsComplete**](IntegrationsApi.md#integrationscomplete) | **POST** /v1/integrations/oauth/complete | Finish connecting a provider |
| [**integrationsConnect**](IntegrationsApi.md#integrationsconnect) | **POST** /v1/integrations/{provider}/connect | Start connecting a provider |
| [**integrationsCreateBinding**](IntegrationsApi.md#integrationscreatebinding) | **POST** /v1/integrations/bindings | Create a binding |
| [**integrationsCreateDrivePickerSession**](IntegrationsApi.md#integrationscreatedrivepickersession) | **POST** /v1/integrations/connections/{id}/google-drive/picker | Open the Google Drive folder picker |
| [**integrationsCreateStorageFolder**](IntegrationsApi.md#integrationscreatestoragefolder) | **POST** /v1/integrations/connections/{id}/folders | Create a folder in a connected storage account |
| [**integrationsDeleteBinding**](IntegrationsApi.md#integrationsdeletebinding) | **DELETE** /v1/integrations/bindings/{id} | Delete a binding |
| [**integrationsDisconnect**](IntegrationsApi.md#integrationsdisconnect) | **DELETE** /v1/integrations/connections/{id} | Disconnect a provider |
| [**integrationsList**](IntegrationsApi.md#integrationslist) | **GET** /v1/integrations | List providers with their connection and bindings |
| [**integrationsListJobs**](IntegrationsApi.md#integrationslistjobs) | **GET** /v1/integrations/jobs | List recent integration jobs |
| [**integrationsListSlackChannels**](IntegrationsApi.md#integrationslistslackchannels) | **GET** /v1/integrations/connections/{id}/slack/channels | List Slack channels the connection can post to |
| [**integrationsListStorageFolders**](IntegrationsApi.md#integrationsliststoragefolders) | **GET** /v1/integrations/connections/{id}/folders | List folders of a connected storage account |
| [**integrationsListTeamsChannels**](IntegrationsApi.md#integrationslistteamschannels) | **GET** /v1/integrations/connections/{id}/teams/channels | List a team\&#39;s channels the connection can post to |
| [**integrationsListTeamsTeams**](IntegrationsApi.md#integrationslistteamsteams) | **GET** /v1/integrations/connections/{id}/teams/teams | List the teams the connected Microsoft account belongs to |
| [**integrationsRetryJob**](IntegrationsApi.md#integrationsretryjob) | **POST** /v1/integrations/jobs/{id}/retry | Retry a job |
| [**integrationsTestBinding**](IntegrationsApi.md#integrationstestbinding) | **POST** /v1/integrations/bindings/{id}/test | Test a binding |
| [**integrationsUpdateBinding**](IntegrationsApi.md#integrationsupdatebinding) | **PATCH** /v1/integrations/bindings/{id} | Update a binding |
| [**storageImportCreateDrivePickerSession**](IntegrationsApi.md#storageimportcreatedrivepickersession) | **POST** /v1/integrations/import/google_drive/picker | Open the Google Picker on your own Drive |
| [**storageImportGetPolicy**](IntegrationsApi.md#storageimportgetpolicy) | **GET** /v1/integrations/import/policy | Read which storage providers members may import from |
| [**storageImportImportFile**](IntegrationsApi.md#storageimportimportfile) | **POST** /v1/integrations/import/{provider}/file | Import a PDF from your connected storage account |
| [**storageImportListFiles**](IntegrationsApi.md#storageimportlistfiles) | **GET** /v1/integrations/import/{provider}/files | Browse your connected storage account |
| [**storageImportListSources**](IntegrationsApi.md#storageimportlistsources) | **GET** /v1/integrations/import/sources | List storage providers you can import a PDF from |
| [**storageImportSetPolicy**](IntegrationsApi.md#storageimportsetpolicy) | **PATCH** /v1/integrations/import/policy | Set which storage providers members may import from |



## integrationsComplete

> CompleteIntegrationConnectResponseDto integrationsComplete(completeIntegrationConnectDto)

Finish connecting a provider

Called by the web &#x60;/oauth/callback&#x60; page with the provider\&#39;s &#x60;code&#x60; and &#x60;state&#x60;. The workspace comes from the signed state. The state also says whether this is a workspace connection or a person\&#39;s own storage connection; for the latter &#x60;workspaceId&#x60; and &#x60;connection&#x60; are null and &#x60;personal&#x60; is true. Signed-in users only; API keys get 403.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsCompleteRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // CompleteIntegrationConnectDto
    completeIntegrationConnectDto: ...,
  } satisfies IntegrationsCompleteRequest;

  try {
    const data = await api.integrationsComplete(body);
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
| **completeIntegrationConnectDto** | [CompleteIntegrationConnectDto](CompleteIntegrationConnectDto.md) |  | |

### Return type

[**CompleteIntegrationConnectResponseDto**](CompleteIntegrationConnectResponseDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **400** | State expired or invalid, or the provider rejected the code |  -  |
| **403** | API key, different user, or not an owner/admin |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsConnect

> StartIntegrationConnectResponseDto integrationsConnect(provider, startIntegrationConnectDto)

Start connecting a provider

Returns the provider consent URL. Signed-in users only; API keys get 403.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsConnectRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // 'google_drive' | 'onedrive' | 'dropbox' | 'box' | 'slack' | 'teams' | 'hubspot'
    provider: provider_example,
    // StartIntegrationConnectDto
    startIntegrationConnectDto: ...,
  } satisfies IntegrationsConnectRequest;

  try {
    const data = await api.integrationsConnect(body);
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
| **provider** | `google_drive`, `onedrive`, `dropbox`, `box`, `slack`, `teams`, `hubspot` |  | [Defaults to `undefined`] [Enum: google_drive, onedrive, dropbox, box, slack, teams, hubspot] |
| **startIntegrationConnectDto** | [StartIntegrationConnectDto](StartIntegrationConnectDto.md) |  | |

### Return type

[**StartIntegrationConnectResponseDto**](StartIntegrationConnectResponseDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **400** | Provider not configured on this server |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsCreateBinding

> IntegrationBindingDto integrationsCreateBinding(createIntegrationBindingDto)

Create a binding

Runs an action on the chosen events. &#x60;config&#x60; is validated against the action\&#39;s schema.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsCreateBindingRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // CreateIntegrationBindingDto
    createIntegrationBindingDto: ...,
  } satisfies IntegrationsCreateBindingRequest;

  try {
    const data = await api.integrationsCreateBinding(body);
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
| **createIntegrationBindingDto** | [CreateIntegrationBindingDto](CreateIntegrationBindingDto.md) |  | |

### Return type

[**IntegrationBindingDto**](IntegrationBindingDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsCreateDrivePickerSession

> GoogleDrivePickerSessionDto integrationsCreateDrivePickerSession(id)

Open the Google Drive folder picker

Returns a short-lived &#x60;drive.file&#x60; access token of the connected Google account plus the Picker key and app id, so the browser can let an admin choose a folder. Signed-in users only; API keys get 403.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsCreateDrivePickerSessionRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // string | Google Drive connection ID
    id: id_example,
  } satisfies IntegrationsCreateDrivePickerSessionRequest;

  try {
    const data = await api.integrationsCreateDrivePickerSession(body);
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
| **id** | `string` | Google Drive connection ID | [Defaults to `undefined`] |

### Return type

[**GoogleDrivePickerSessionDto**](GoogleDrivePickerSessionDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **400** | Not a Drive connection, access expired, or the picker is not configured |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsCreateStorageFolder

> StorageFolderDto integrationsCreateStorageFolder(id, createStorageFolderDto)

Create a folder in a connected storage account

Creates a folder in the connected OneDrive, Dropbox or Box account while an admin chooses where signed documents are saved. A folder that already has the name is returned instead. Signed-in users only; API keys get 403.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsCreateStorageFolderRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // string | OneDrive, Dropbox or Box connection ID
    id: id_example,
    // CreateStorageFolderDto
    createStorageFolderDto: ...,
  } satisfies IntegrationsCreateStorageFolderRequest;

  try {
    const data = await api.integrationsCreateStorageFolder(body);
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
| **id** | `string` | OneDrive, Dropbox or Box connection ID | [Defaults to `undefined`] |
| **createStorageFolderDto** | [CreateStorageFolderDto](CreateStorageFolderDto.md) |  | |

### Return type

[**StorageFolderDto**](StorageFolderDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** |  |  -  |
| **400** | Not a storage connection, access expired, or the folder cannot be created there |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsDeleteBinding

> integrationsDeleteBinding(id)

Delete a binding

Stops the action from running and deletes its job history. Nothing is removed at the provider.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsDeleteBindingRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // string | Binding ID
    id: id_example,
  } satisfies IntegrationsDeleteBindingRequest;

  try {
    const data = await api.integrationsDeleteBinding(body);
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
| **id** | `string` | Binding ID | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Deleted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsDisconnect

> integrationsDisconnect(id)

Disconnect a provider

Revokes the token at the provider (best-effort) and deletes the connection with its bindings and job history. Files already created at the provider stay.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsDisconnectRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // string | Connection ID
    id: id_example,
  } satisfies IntegrationsDisconnectRequest;

  try {
    const data = await api.integrationsDisconnect(body);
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
| **id** | `string` | Connection ID | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Disconnected |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsList

> Array&lt;IntegrationProviderInfoDto&gt; integrationsList()

List providers with their connection and bindings

One entry per supported provider, in a fixed order, whether or not it is connected.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsListRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  try {
    const data = await api.integrationsList();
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

[**Array&lt;IntegrationProviderInfoDto&gt;**](IntegrationProviderInfoDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsListJobs

> Array&lt;IntegrationJobDto&gt; integrationsListJobs(provider, bindingId, limit)

List recent integration jobs

Newest first. Filter by &#x60;provider&#x60; or &#x60;bindingId&#x60;; &#x60;limit&#x60; up to 50 (default 25).

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsListJobsRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // 'google_drive' | 'onedrive' | 'dropbox' | 'box' | 'slack' | 'teams' | 'hubspot' (optional)
    provider: provider_example,
    // string (optional)
    bindingId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number (optional)
    limit: 56,
  } satisfies IntegrationsListJobsRequest;

  try {
    const data = await api.integrationsListJobs(body);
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
| **provider** | `google_drive`, `onedrive`, `dropbox`, `box`, `slack`, `teams`, `hubspot` |  | [Optional] [Defaults to `undefined`] [Enum: google_drive, onedrive, dropbox, box, slack, teams, hubspot] |
| **bindingId** | `string` |  | [Optional] [Defaults to `undefined`] |
| **limit** | `number` |  | [Optional] [Defaults to `25`] |

### Return type

[**Array&lt;IntegrationJobDto&gt;**](IntegrationJobDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsListSlackChannels

> Array&lt;SlackChannelDto&gt; integrationsListSlackChannels(id)

List Slack channels the connection can post to

Public channels, plus private channels the bot can see. Private channels where the bot is not a member have &#x60;isMember: false&#x60; and cannot be posted to until it is invited.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsListSlackChannelsRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // string | Slack connection ID
    id: id_example,
  } satisfies IntegrationsListSlackChannelsRequest;

  try {
    const data = await api.integrationsListSlackChannels(body);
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
| **id** | `string` | Slack connection ID | [Defaults to `undefined`] |

### Return type

[**Array&lt;SlackChannelDto&gt;**](SlackChannelDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsListStorageFolders

> StorageFolderListingDto integrationsListStorageFolders(id, folderId, cursor)

List folders of a connected storage account

Folders of the connected OneDrive, Dropbox or Box account, one level at a time, so an admin can choose where signed documents are saved. Google Drive uses its own picker. Signed-in users only; API keys get 403.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsListStorageFoldersRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // string | OneDrive, Dropbox or Box connection ID
    id: id_example,
    // string | Folder to look inside, an `id` from a previous listing. Omit for the top of the account. (optional)
    folderId: folderId_example,
    // string | `nextCursor` of the previous page, sent with the same `folderId`. (optional)
    cursor: cursor_example,
  } satisfies IntegrationsListStorageFoldersRequest;

  try {
    const data = await api.integrationsListStorageFolders(body);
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
| **id** | `string` | OneDrive, Dropbox or Box connection ID | [Defaults to `undefined`] |
| **folderId** | `string` | Folder to look inside, an &#x60;id&#x60; from a previous listing. Omit for the top of the account. | [Optional] [Defaults to `undefined`] |
| **cursor** | `string` | &#x60;nextCursor&#x60; of the previous page, sent with the same &#x60;folderId&#x60;. | [Optional] [Defaults to `undefined`] |

### Return type

[**StorageFolderListingDto**](StorageFolderListingDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **400** | Not a browsable storage connection, access expired, or the folder is gone |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsListTeamsChannels

> Array&lt;TeamsChannelDto&gt; integrationsListTeamsChannels(id, teamId)

List a team\&#39;s channels the connection can post to

Private and shared channels appear only when the connected user is a member.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsListTeamsChannelsRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // string | Microsoft Teams connection ID
    id: id_example,
    // string | Team ID
    teamId: teamId_example,
  } satisfies IntegrationsListTeamsChannelsRequest;

  try {
    const data = await api.integrationsListTeamsChannels(body);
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
| **id** | `string` | Microsoft Teams connection ID | [Defaults to `undefined`] |
| **teamId** | `string` | Team ID | [Defaults to `undefined`] |

### Return type

[**Array&lt;TeamsChannelDto&gt;**](TeamsChannelDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsListTeamsTeams

> Array&lt;TeamsTeamDto&gt; integrationsListTeamsTeams(id)

List the teams the connected Microsoft account belongs to

Teams the user is a direct member of, without archived ones.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsListTeamsTeamsRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // string | Microsoft Teams connection ID
    id: id_example,
  } satisfies IntegrationsListTeamsTeamsRequest;

  try {
    const data = await api.integrationsListTeamsTeams(body);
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
| **id** | `string` | Microsoft Teams connection ID | [Defaults to `undefined`] |

### Return type

[**Array&lt;TeamsTeamDto&gt;**](TeamsTeamDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsRetryJob

> IntegrationJobDto integrationsRetryJob(id)

Retry a job

Resets a failed, exhausted or skipped job and runs it again immediately.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsRetryJobRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // string | Job ID
    id: id_example,
  } satisfies IntegrationsRetryJobRequest;

  try {
    const data = await api.integrationsRetryJob(body);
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
| **id** | `string` | Job ID | [Defaults to `undefined`] |

### Return type

[**IntegrationJobDto**](IntegrationJobDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **409** | Job is not in a retryable state |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsTestBinding

> IntegrationTestResultDto integrationsTestBinding(id)

Test a binding

Runs the action\&#39;s test (e.g. posts a test Slack message). Failures are reported in the body, not as an HTTP error.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsTestBindingRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // string | Binding ID
    id: id_example,
  } satisfies IntegrationsTestBindingRequest;

  try {
    const data = await api.integrationsTestBinding(body);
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
| **id** | `string` | Binding ID | [Defaults to `undefined`] |

### Return type

[**IntegrationTestResultDto**](IntegrationTestResultDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationsUpdateBinding

> IntegrationBindingDto integrationsUpdateBinding(id, updateIntegrationBindingDto)

Update a binding

Change events, config or the enabled flag. A new &#x60;config&#x60; is validated against the action\&#39;s schema and applied at the provider (e.g. renaming the Drive folder) before saving.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { IntegrationsUpdateBindingRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
    // Configure HTTP bearer authorization: api-key
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // string | Binding ID
    id: id_example,
    // UpdateIntegrationBindingDto
    updateIntegrationBindingDto: ...,
  } satisfies IntegrationsUpdateBindingRequest;

  try {
    const data = await api.integrationsUpdateBinding(body);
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
| **id** | `string` | Binding ID | [Defaults to `undefined`] |
| **updateIntegrationBindingDto** | [UpdateIntegrationBindingDto](UpdateIntegrationBindingDto.md) |  | |

### Return type

[**IntegrationBindingDto**](IntegrationBindingDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt), [api-key](../README.md#api-key)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## storageImportCreateDrivePickerSession

> GoogleDrivePickerSessionDto storageImportCreateDrivePickerSession()

Open the Google Picker on your own Drive

Returns a short-lived &#x60;drive.file&#x60; access token of your connected Google account plus the Picker key and app id, so the browser can let you choose a PDF. Signed-in users only; API keys get 403.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { StorageImportCreateDrivePickerSessionRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  try {
    const data = await api.storageImportCreateDrivePickerSession();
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

[**GoogleDrivePickerSessionDto**](GoogleDrivePickerSessionDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **400** | You have not connected this provider, or it must be connected again (&#x60;code: IMPORT_RECONNECT_REQUIRED&#x60;) |  -  |
| **403** | The workspace has switched this provider off (&#x60;code: IMPORT_PROVIDER_DISABLED&#x60;) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## storageImportGetPolicy

> StorageImportPolicyDto storageImportGetPolicy()

Read which storage providers members may import from

Any member can read it. Signed-in users only; API keys get 403.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { StorageImportGetPolicyRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  try {
    const data = await api.storageImportGetPolicy();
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

[**StorageImportPolicyDto**](StorageImportPolicyDto.md)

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


## storageImportImportFile

> StorageImportedFileDto storageImportImportFile(provider, importStorageFileDto)

Import a PDF from your connected storage account

Downloads the file with your own connection and returns its bytes. Only PDFs of at most 10 MB are accepted; both are checked against the downloaded bytes. Nothing is stored. Signed-in users only; API keys get 403.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { StorageImportImportFileRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // 'google_drive' | 'onedrive' | 'dropbox' | 'box'
    provider: provider_example,
    // ImportStorageFileDto
    importStorageFileDto: ...,
  } satisfies StorageImportImportFileRequest;

  try {
    const data = await api.storageImportImportFile(body);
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
| **importStorageFileDto** | [ImportStorageFileDto](ImportStorageFileDto.md) |  | |

### Return type

[**StorageImportedFileDto**](StorageImportedFileDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **400** | Not a PDF (&#x60;IMPORT_NOT_PDF&#x60;), file gone (&#x60;IMPORT_FILE_UNAVAILABLE&#x60;), or: You have not connected this provider, or it must be connected again (&#x60;code: IMPORT_RECONNECT_REQUIRED&#x60;) |  -  |
| **403** | The workspace has switched this provider off (&#x60;code: IMPORT_PROVIDER_DISABLED&#x60;) |  -  |
| **413** | Larger than 10 MB (&#x60;IMPORT_TOO_LARGE&#x60;) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## storageImportListFiles

> StorageImportListingDto storageImportListFiles(provider, folderId, cursor, q)

Browse your connected storage account

Folders and PDF files of one folder, or with &#x60;q&#x60; the PDF files whose name matches anywhere in the account. Not available for Google Drive, whose files are chosen in the Google Picker. Signed-in users only; API keys get 403.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { StorageImportListFilesRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // 'google_drive' | 'onedrive' | 'dropbox' | 'box'
    provider: provider_example,
    // string | Folder to list, an `id` from a previous listing. Omit for the top of the account. (optional)
    folderId: folderId_example,
    // string | `nextCursor` of the previous page, sent with the same `folderId` and `q`. (optional)
    cursor: cursor_example,
    // string | Search PDF file names across the account instead of listing a folder. (optional)
    q: q_example,
  } satisfies StorageImportListFilesRequest;

  try {
    const data = await api.storageImportListFiles(body);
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
| **folderId** | `string` | Folder to list, an &#x60;id&#x60; from a previous listing. Omit for the top of the account. | [Optional] [Defaults to `undefined`] |
| **cursor** | `string` | &#x60;nextCursor&#x60; of the previous page, sent with the same &#x60;folderId&#x60; and &#x60;q&#x60;. | [Optional] [Defaults to `undefined`] |
| **q** | `string` | Search PDF file names across the account instead of listing a folder. | [Optional] [Defaults to `undefined`] |

### Return type

[**StorageImportListingDto**](StorageImportListingDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **400** | You have not connected this provider, or it must be connected again (&#x60;code: IMPORT_RECONNECT_REQUIRED&#x60;) |  -  |
| **403** | The workspace has switched this provider off (&#x60;code: IMPORT_PROVIDER_DISABLED&#x60;) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## storageImportListSources

> Array&lt;StorageImportSourceDto&gt; storageImportListSources()

List storage providers you can import a PDF from

One entry per storage provider this workspace allows, with the state of your own connection to it: &#x60;ready&#x60;, &#x60;not_connected&#x60; or &#x60;needs_reauth&#x60;. Signed-in users only; API keys get 403.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { StorageImportListSourcesRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  try {
    const data = await api.storageImportListSources();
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

[**Array&lt;StorageImportSourceDto&gt;**](StorageImportSourceDto.md)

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


## storageImportSetPolicy

> StorageImportPolicyDto storageImportSetPolicy(updateStorageImportPolicyDto)

Set which storage providers members may import from

Replaces the list of switched-off providers. Members\&#39; own connections are untouched; they just cannot be used in this workspace. Owners and admins, signed in; API keys get 403.

### Example

```ts
import {
  Configuration,
  IntegrationsApi,
} from '@signvoy/node';
import type { StorageImportSetPolicyRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: clerk-jwt
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new IntegrationsApi(config);

  const body = {
    // UpdateStorageImportPolicyDto
    updateStorageImportPolicyDto: ...,
  } satisfies StorageImportSetPolicyRequest;

  try {
    const data = await api.storageImportSetPolicy(body);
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
| **updateStorageImportPolicyDto** | [UpdateStorageImportPolicyDto](UpdateStorageImportPolicyDto.md) |  | |

### Return type

[**StorageImportPolicyDto**](StorageImportPolicyDto.md)

### Authorization

[clerk-jwt](../README.md#clerk-jwt)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


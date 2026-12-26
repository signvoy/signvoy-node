# SigningApi

All URIs are relative to *https://api.signvoy.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**signerAttachmentsConfirmUpload**](SigningApi.md#signerattachmentsconfirmupload) | **POST** /v1/sign/{token}/attachments/{attachmentId}/confirm | Confirm an attachment upload |
| [**signerAttachmentsDownloadOwn**](SigningApi.md#signerattachmentsdownloadown) | **GET** /v1/sign/{token}/attachments/{attachmentId}/download | Download one of your attachments |
| [**signerAttachmentsListOwn**](SigningApi.md#signerattachmentslistown) | **GET** /v1/sign/{token}/attachments | List your attachments |
| [**signerAttachmentsRemoveUpload**](SigningApi.md#signerattachmentsremoveupload) | **DELETE** /v1/sign/{token}/attachments/{attachmentId} | Remove an attachment |
| [**signerAttachmentsRequestUpload**](SigningApi.md#signerattachmentsrequestupload) | **POST** /v1/sign/{token}/attachments | Request an attachment upload slot |
| [**signerVerificationSend**](SigningApi.md#signerverificationsend) | **POST** /v1/sign/{token}/verification/send | Send a one-time verification code |
| [**signerVerificationStatus**](SigningApi.md#signerverificationstatus) | **GET** /v1/sign/{token}/verification | Get the verification requirement |
| [**signerVerificationVerify**](SigningApi.md#signerverificationverify) | **POST** /v1/sign/{token}/verification/verify | Submit a verification code |
| [**signingAcceptConsent**](SigningApi.md#signingacceptconsent) | **POST** /v1/sign/{token}/consent | Accept electronic records and signatures |
| [**signingDecline**](SigningApi.md#signingdecline) | **POST** /v1/sign/{token}/decline | Decline to sign |
| [**signingDocumentUrl**](SigningApi.md#signingdocumenturl) | **GET** /v1/sign/{token}/document | Get a download link for the document |
| [**signingGetContext**](SigningApi.md#signinggetcontext) | **GET** /v1/sign/{token} | Get signing context |
| [**signingGetDraft**](SigningApi.md#signinggetdraft) | **GET** /v1/sign/{token}/draft | Get saved draft |
| [**signingSaveDraft**](SigningApi.md#signingsavedraft) | **POST** /v1/sign/{token}/draft | Save draft |
| [**signingSubmit**](SigningApi.md#signingsubmit) | **POST** /v1/sign/{token}/submit | Submit signature |



## signerAttachmentsConfirmUpload

> AttachmentDto signerAttachmentsConfirmUpload(attachmentId, token)

Confirm an attachment upload

Reads the uploaded object back, checks its size and leading bytes against the declared type, records its SHA-256 and marks it confirmed. A file that fails a check is deleted. Idempotent once confirmed.

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SignerAttachmentsConfirmUploadRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Attachment UUID
    attachmentId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Unique signing token sent to recipient
    token: token_example,
  } satisfies SignerAttachmentsConfirmUploadRequest;

  try {
    const data = await api.signerAttachmentsConfirmUpload(body);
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
| **attachmentId** | `string` | Attachment UUID | [Defaults to `undefined`] |
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |

### Return type

[**AttachmentDto**](AttachmentDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **400** | Malformed attachment id |  -  |
| **401** | Invalid or expired signing token |  -  |
| **404** | No such attachment of yours |  -  |
| **409** | &#x60;ATTACHMENTS_CLOSED&#x60; |  -  |
| **422** | &#x60;ATTACHMENT_UPLOAD_INVALID&#x60; (not uploaded yet, or wrong size), &#x60;ATTACHMENT_TOO_LARGE&#x60; or &#x60;ATTACHMENT_TYPE_NOT_ALLOWED&#x60; |  -  |
| **429** | Too many requests |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## signerAttachmentsDownloadOwn

> AttachmentDownloadDto signerAttachmentsDownloadOwn(attachmentId, token)

Download one of your attachments

A presigned link, valid for 5 minutes, that downloads one of your own confirmed files. Available until you submit.

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SignerAttachmentsDownloadOwnRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Attachment UUID
    attachmentId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Unique signing token sent to recipient
    token: token_example,
  } satisfies SignerAttachmentsDownloadOwnRequest;

  try {
    const data = await api.signerAttachmentsDownloadOwn(body);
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
| **attachmentId** | `string` | Attachment UUID | [Defaults to `undefined`] |
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |

### Return type

[**AttachmentDownloadDto**](AttachmentDownloadDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **400** | Malformed attachment id |  -  |
| **401** | Invalid or expired signing token |  -  |
| **404** | No such confirmed attachment of yours |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## signerAttachmentsListOwn

> Array&lt;AttachmentDto&gt; signerAttachmentsListOwn(token)

List your attachments

Your own pending and confirmed uploads on this document. Other recipients\&#39; files are never listed.

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SignerAttachmentsListOwnRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Unique signing token sent to recipient
    token: token_example,
  } satisfies SignerAttachmentsListOwnRequest;

  try {
    const data = await api.signerAttachmentsListOwn(body);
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
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |

### Return type

[**Array&lt;AttachmentDto&gt;**](AttachmentDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **401** | Invalid or expired signing token |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## signerAttachmentsRemoveUpload

> signerAttachmentsRemoveUpload(attachmentId, token)

Remove an attachment

Withdraws one of your files before you submit and deletes it from storage. Idempotent.

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SignerAttachmentsRemoveUploadRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Attachment UUID
    attachmentId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Unique signing token sent to recipient
    token: token_example,
  } satisfies SignerAttachmentsRemoveUploadRequest;

  try {
    const data = await api.signerAttachmentsRemoveUpload(body);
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
| **attachmentId** | `string` | Attachment UUID | [Defaults to `undefined`] |
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Removed |  -  |
| **400** | Malformed attachment id |  -  |
| **401** | Invalid or expired signing token |  -  |
| **404** | No such attachment of yours |  -  |
| **409** | &#x60;ATTACHMENTS_CLOSED&#x60; |  -  |
| **429** | Too many requests |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## signerAttachmentsRequestUpload

> AttachmentUploadSlotDto signerAttachmentsRequestUpload(token, requestAttachmentUploadDto)

Request an attachment upload slot

Checks the field, the per-field file count (5), the size (10 MB) and the type (PDF, PNG, JPG or DOCX), records a pending upload and returns a presigned PUT URL that accepts exactly the declared number of bytes. Call the confirm route once the upload finishes.

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SignerAttachmentsRequestUploadRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Unique signing token sent to recipient
    token: token_example,
    // RequestAttachmentUploadDto
    requestAttachmentUploadDto: ...,
  } satisfies SignerAttachmentsRequestUploadRequest;

  try {
    const data = await api.signerAttachmentsRequestUpload(body);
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
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |
| **requestAttachmentUploadDto** | [RequestAttachmentUploadDto](RequestAttachmentUploadDto.md) |  | |

### Return type

[**AttachmentUploadSlotDto**](AttachmentUploadSlotDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** |  |  -  |
| **400** | Malformed request body |  -  |
| **401** | Invalid or expired signing token |  -  |
| **403** | Recipient\&#39;s role does not permit attaching files |  -  |
| **409** | &#x60;ATTACHMENTS_CLOSED&#x60;: the document is not out for signing, or this recipient has already finished |  -  |
| **422** | &#x60;ATTACHMENT_FIELD_INVALID&#x60;, &#x60;TOO_MANY_ATTACHMENTS&#x60;, &#x60;ATTACHMENT_TOO_LARGE&#x60;, &#x60;ATTACHMENT_TYPE_NOT_ALLOWED&#x60; or &#x60;ATTACHMENT_UPLOAD_INVALID&#x60; (empty file) |  -  |
| **429** | Too many requests |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## signerVerificationSend

> SignerVerificationSendResultDto signerVerificationSend(token)

Send a one-time verification code

Emails a fresh 6-digit code to the recipient, valid for 10 minutes and for one use. Any earlier code stops working. Limited to one a minute and five an hour per recipient.

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SignerVerificationSendRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Unique signing token sent to recipient
    token: token_example,
  } satisfies SignerVerificationSendRequest;

  try {
    const data = await api.signerVerificationSend(body);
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
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |

### Return type

[**SignerVerificationSendResultDto**](SignerVerificationSendResultDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **400** | This recipient is not verified by a one-time code |  -  |
| **401** | Invalid or expired signing token |  -  |
| **423** | &#x60;SIGNER_VERIFICATION_LOCKED&#x60;: too many incorrect codes |  -  |
| **429** | &#x60;SIGNER_VERIFICATION_SEND_LIMITED&#x60; (with &#x60;retryAt&#x60;), or too many requests |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## signerVerificationStatus

> SignerVerificationStatusDto signerVerificationStatus(token)

Get the verification requirement

Whether this recipient must pass a check before the document opens, which kind, and whether this request already carries a live verification session (&#x60;X-Signer-Verification&#x60; header). Returns nothing about the document itself.

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SignerVerificationStatusRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Unique signing token sent to recipient
    token: token_example,
  } satisfies SignerVerificationStatusRequest;

  try {
    const data = await api.signerVerificationStatus(body);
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
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |

### Return type

[**SignerVerificationStatusDto**](SignerVerificationStatusDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **401** | Invalid or expired signing token |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## signerVerificationVerify

> SignerVerificationPassDto signerVerificationVerify(token, submitVerificationCodeDto)

Submit a verification code

Checks the access code or one-time code. On success returns a verification session to send as the &#x60;X-Signer-Verification&#x60; header on every other signing request; it lasts two hours. Five incorrect codes in a row lock the recipient out.

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SignerVerificationVerifyRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Unique signing token sent to recipient
    token: token_example,
    // SubmitVerificationCodeDto
    submitVerificationCodeDto: ...,
  } satisfies SignerVerificationVerifyRequest;

  try {
    const data = await api.signerVerificationVerify(body);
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
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |
| **submitVerificationCodeDto** | [SubmitVerificationCodeDto](SubmitVerificationCodeDto.md) |  | |

### Return type

[**SignerVerificationPassDto**](SignerVerificationPassDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **400** | &#x60;SIGNER_VERIFICATION_FAILED&#x60; (with &#x60;attemptsRemaining&#x60;): the code is incorrect or has expired. Also returned for a malformed body. |  -  |
| **401** | Invalid or expired signing token |  -  |
| **423** | &#x60;SIGNER_VERIFICATION_LOCKED&#x60;: too many incorrect codes. &#x60;lockedUntil&#x60; is present when the lock clears by itself; otherwise the sender must reset it. |  -  |
| **429** | Too many requests |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## signingAcceptConsent

> signingAcceptConsent(token)

Accept electronic records and signatures

Records the recipient\&#39;s consent to electronic records and signatures at the server\&#39;s current time, with their IP address and user agent. Idempotent: a repeat call returns the time first recorded.

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SigningAcceptConsentRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Unique signing token sent to recipient
    token: token_example,
  } satisfies SigningAcceptConsentRequest;

  try {
    const data = await api.signingAcceptConsent(body);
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
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Consent recorded |  -  |
| **401** | Invalid or expired signing token |  -  |
| **403** | Recipient\&#39;s role does not permit signing |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## signingDecline

> signingDecline(token, declineDto)

Decline to sign

Allows recipient to decline signing the document with a reason

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SigningDeclineRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Unique signing token sent to recipient
    token: token_example,
    // DeclineDto
    declineDto: ...,
  } satisfies SigningDeclineRequest;

  try {
    const data = await api.signingDecline(body);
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
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |
| **declineDto** | [DeclineDto](DeclineDto.md) |  | |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Document declined successfully |  -  |
| **400** | Invalid decline reason or document already processed |  -  |
| **401** | Invalid or expired signing token |  -  |
| **403** | Recipient\&#39;s role does not permit declining |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## signingDocumentUrl

> signingDocumentUrl(token)

Get a download link for the document

Presigned URL for the document as it stands for this recipient. A CC or viewer placed mid-order receives the snapshot as of their step; once the document is complete, everyone gets the certified final PDF.

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SigningDocumentUrlRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Unique signing token sent to recipient
    token: token_example,
  } satisfies SigningDocumentUrlRequest;

  try {
    const data = await api.signingDocumentUrl(body);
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
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Download URL issued |  -  |
| **401** | Invalid or expired signing token |  -  |
| **409** | No rendered PDF exists for this document yet |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## signingGetContext

> signingGetContext(token)

Get signing context

Retrieves document and field information for a recipient using their signing token

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SigningGetContextRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Unique signing token sent to recipient
    token: token_example,
  } satisfies SigningGetContextRequest;

  try {
    const data = await api.signingGetContext(body);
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
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Signing context retrieved successfully |  -  |
| **401** | Invalid or expired signing token |  -  |
| **404** | Document or recipient not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## signingGetDraft

> signingGetDraft(token)

Get saved draft

Retrieves previously saved draft values for the recipient

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SigningGetDraftRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Unique signing token sent to recipient
    token: token_example,
  } satisfies SigningGetDraftRequest;

  try {
    const data = await api.signingGetDraft(body);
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
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Draft retrieved successfully |  -  |
| **204** | No draft exists |  -  |
| **401** | Invalid or expired signing token |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## signingSaveDraft

> signingSaveDraft(token, saveDraftDto)

Save draft

Saves recipient\&#39;s progress without submitting the document

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SigningSaveDraftRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Unique signing token sent to recipient
    token: token_example,
    // SaveDraftDto
    saveDraftDto: ...,
  } satisfies SigningSaveDraftRequest;

  try {
    const data = await api.signingSaveDraft(body);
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
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |
| **saveDraftDto** | [SaveDraftDto](SaveDraftDto.md) |  | |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Draft saved successfully |  -  |
| **400** | A value does not match the field value schema |  -  |
| **401** | Invalid or expired signing token |  -  |
| **413** | Request body over the signing payload limit |  -  |
| **422** | A value is over its cap (image bytes, total image bytes, text length) or its kind does not fit its field. Values for fields that belong to another recipient, or to no field, are dropped rather than rejected. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## signingSubmit

> signingSubmit(token, submitSigningDto)

Submit signature

Submits the completed document with recipient\&#39;s signatures and data

### Example

```ts
import {
  Configuration,
  SigningApi,
} from '@signvoy/node';
import type { SigningSubmitRequest } from '@signvoy/node';

async function example() {
  console.log("🚀 Testing @signvoy/node SDK...");
  const api = new SigningApi();

  const body = {
    // string | Unique signing token sent to recipient
    token: token_example,
    // SubmitSigningDto
    submitSigningDto: ...,
  } satisfies SigningSubmitRequest;

  try {
    const data = await api.signingSubmit(body);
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
| **token** | `string` | Unique signing token sent to recipient | [Defaults to `undefined`] |
| **submitSigningDto** | [SubmitSigningDto](SubmitSigningDto.md) |  | |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Document submitted successfully |  -  |
| **400** | Invalid or incomplete field values |  -  |
| **401** | Invalid or expired signing token |  -  |
| **403** | Recipient\&#39;s role does not permit signing (a CC recipient holds a read-only copy link) |  -  |
| **409** | Document already submitted or in invalid state |  -  |
| **413** | Request body over the signing payload limit |  -  |
| **422** | A value is over its cap (image bytes, total image bytes, text length) or its kind does not fit its field |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


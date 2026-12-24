# InvoicePDFs\DocumentsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**archiveDocument()**](DocumentsApi.md#archiveDocument) | **POST** /api/v1/documents/{document_id}/archive | Archive Document |
| [**calculateDocument()**](DocumentsApi.md#calculateDocument) | **POST** /api/v1/documents/calculate | Calculate Document |
| [**createDocument()**](DocumentsApi.md#createDocument) | **POST** /api/v1/documents | Create Document |
| [**createDocumentRender()**](DocumentsApi.md#createDocumentRender) | **POST** /api/v1/documents/{document_id}/renders | Create Document Render |
| [**deleteDocument()**](DocumentsApi.md#deleteDocument) | **DELETE** /api/v1/documents/{document_id} | Delete Document |
| [**duplicateDocument()**](DocumentsApi.md#duplicateDocument) | **POST** /api/v1/documents/{document_id}/duplicate | Duplicate Document |
| [**finalizeDocument()**](DocumentsApi.md#finalizeDocument) | **POST** /api/v1/documents/{document_id}/finalize | Finalize Document |
| [**getDocument()**](DocumentsApi.md#getDocument) | **GET** /api/v1/documents/{document_id} | Get Document |
| [**issueDocument()**](DocumentsApi.md#issueDocument) | **POST** /api/v1/documents/{document_id}/issue | Issue Document |
| [**listDocumentDeliveries()**](DocumentsApi.md#listDocumentDeliveries) | **GET** /api/v1/documents/{document_id}/deliveries | List Document Deliveries |
| [**listDocuments()**](DocumentsApi.md#listDocuments) | **GET** /api/v1/documents | List Documents |
| [**markPaid()**](DocumentsApi.md#markPaid) | **POST** /api/v1/documents/{document_id}/mark-paid | Mark Paid |
| [**markSent()**](DocumentsApi.md#markSent) | **POST** /api/v1/documents/{document_id}/mark-sent | Mark Sent |
| [**markUnpaid()**](DocumentsApi.md#markUnpaid) | **POST** /api/v1/documents/{document_id}/mark-unpaid | Mark Unpaid |
| [**renderDocument()**](DocumentsApi.md#renderDocument) | **POST** /api/v1/documents/render | Render Document |
| [**restoreDocument()**](DocumentsApi.md#restoreDocument) | **POST** /api/v1/documents/{document_id}/restore | Restore Document |
| [**sendDocument()**](DocumentsApi.md#sendDocument) | **POST** /api/v1/documents/{document_id}/send | Send Document |
| [**updateDocument()**](DocumentsApi.md#updateDocument) | **PATCH** /api/v1/documents/{document_id} | Update Document |
| [**validateDocument()**](DocumentsApi.md#validateDocument) | **POST** /api/v1/documents/validate | Validate Document |
| [**voidDocument()**](DocumentsApi.md#voidDocument) | **POST** /api/v1/documents/{document_id}/void | Void Document |


## `archiveDocument()`

```php
archiveDocument($document_id): \InvoicePDFs\Model\DocumentResponse
```

Archive Document

Move a document out of the active list.  Archiving hides a document from the default listing without destroying it; `restore_document` brings it back. Drafts are deleted rather than archived.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.

try {
    $result = $apiInstance->archiveDocument($document_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->archiveDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\DocumentResponse**](../Model/DocumentResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `calculateDocument()`

```php
calculateDocument($document_calculate_request): \InvoicePDFs\Model\DocumentCalculateResponse
```

Calculate Document

Compute a document's totals without saving or rendering it.  Use it to show or check a figure before committing to a document — a checkout total, or a sanity check of tax and discounts. It costs no render and creates no document. Like every API call, the request and response are kept in your account's API log. Takes the same body as `render_document`, minus the template and output options.  Returns `data.calculation`: `subtotal`, `discount_total`, `document_discount_total`, `tax_total`, `shipping_total` and `total`, each with its currency — the same figures a render prints. Invalid input is a 422 naming the field.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_calculate_request = new \InvoicePDFs\Model\DocumentCalculateRequest(); // \InvoicePDFs\Model\DocumentCalculateRequest

try {
    $result = $apiInstance->calculateDocument($document_calculate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->calculateDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_calculate_request** | [**\InvoicePDFs\Model\DocumentCalculateRequest**](../Model/DocumentCalculateRequest.md)|  | |

### Return type

[**\InvoicePDFs\Model\DocumentCalculateResponse**](../Model/DocumentCalculateResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createDocument()`

```php
createDocument($document_create_request, $idempotency_key): \InvoicePDFs\Model\DocumentResponse
```

Create Document

Create a stored document — an invoice, quote, credit note or other type — as a `draft`.  Use it when the document should live here: be numbered, finalized, sent, marked paid and listed later. It needs a `business_profile_id` (the seller) and a `customer_id` (the buyer), so create those first. To get a PDF for a document you keep yourself, `render_document` needs neither. To copy an existing document, use `duplicate_document`.  Required: `issue_date`, `currency`, `business_profile_id`, `customer_id` and `line_items`. Leave `number` out and the next number from your numbering sequence for the type is assigned (`INV-0001`, then `INV-0002`…), and returned on the document; send one only to use your own, and a `number` already used is a 409. Send prices and quantities only — the totals are computed here and stored, so the figures read back later are the ones issued. An unknown profile or customer is a 404. Nothing is rendered: once it is final, finalize it with `finalize_document` and render with `create_document_render`. Send an `Idempotency-Key` to make a retry safe.  Returns `data`, the stored document with its `id` and computed `totals`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_create_request = new \InvoicePDFs\Model\DocumentCreateRequest(); // \InvoicePDFs\Model\DocumentCreateRequest
$idempotency_key = 'idempotency_key_example'; // string | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.

try {
    $result = $apiInstance->createDocument($document_create_request, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->createDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_create_request** | [**\InvoicePDFs\Model\DocumentCreateRequest**](../Model/DocumentCreateRequest.md)|  | |
| **idempotency_key** | **string**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**\InvoicePDFs\Model\DocumentResponse**](../Model/DocumentResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createDocumentRender()`

```php
createDocumentRender($document_id, $document_render_options, $idempotency_key): \InvoicePDFs\Model\RenderResponse
```

Create Document Render

Render a stored document to a PDF, and return a link to download it.  Use it for a document that lives here (created with `create_document`); to render one you hold yourself, without saving it here, use `render_document`. A render is also what `send_document` attaches. Each call produces a new PDF and counts one render against the monthly quota; at the limit it is refused with 429 `quota_exceeded`. `format: facturx_pdf` makes a Factur-X / ZUGFeRD invoice, which must pass the e-invoicing rules first.  Returns `data`, the render: its `id`, `status`, `download_url` — signed, so it needs no API key — and `expires_at`, after which the link stops working (`expires_in`, default one hour). An unknown document id is a 404.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.
$document_render_options = new \InvoicePDFs\Model\DocumentRenderOptions(); // \InvoicePDFs\Model\DocumentRenderOptions
$idempotency_key = 'idempotency_key_example'; // string | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.

try {
    $result = $apiInstance->createDocumentRender($document_id, $document_render_options, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->createDocumentRender: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |
| **document_render_options** | [**\InvoicePDFs\Model\DocumentRenderOptions**](../Model/DocumentRenderOptions.md)|  | |
| **idempotency_key** | **string**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**\InvoicePDFs\Model\RenderResponse**](../Model/RenderResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteDocument()`

```php
deleteDocument($document_id): \InvoicePDFs\Model\SimpleBoolResponse
```

Delete Document

Permanently remove a `draft`.  `409` if anything still points at it — a render, a delivery or a payment — naming what does. Finalized documents are voided or archived, not deleted.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.

try {
    $result = $apiInstance->deleteDocument($document_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->deleteDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\SimpleBoolResponse**](../Model/SimpleBoolResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `duplicateDocument()`

```php
duplicateDocument($document_id): \InvoicePDFs\Model\DocumentResponse
```

Duplicate Document

Copy a stored document into a new `draft`, and return the copy.  Use it to bill the same thing again, or to start from an existing document rather than typing it out. The original is not changed. The copy has its own `id`, the same type, parties, line items and currency, recalculated totals, and the next free number derived from the original's (`INV-001-COPY`, then `INV-001-COPY-2`), so it never collides with the document it came from. Edit it with `update_document` before finalizing. Any status can be copied.  Returns `data`, the new draft document. An unknown id is a 404.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.

try {
    $result = $apiInstance->duplicateDocument($document_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->duplicateDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\DocumentResponse**](../Model/DocumentResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `finalizeDocument()`

```php
finalizeDocument($document_id): \InvoicePDFs\Model\DocumentResponse
```

Finalize Document

Issue a `draft`: fix its number and totals.  From here the document is a record. It can be sent, marked paid, voided or archived, but not edited — `update_document` returns `409` afterwards.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.

try {
    $result = $apiInstance->finalizeDocument($document_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->finalizeDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\DocumentResponse**](../Model/DocumentResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDocument()`

```php
getDocument($document_id): \InvoicePDFs\Model\DocumentResponse
```

Get Document

Fetch one stored document by its id — its data, state and totals, not a PDF.  Use it to read a document's status or figures, or to check it before updating, finalizing or sending. To find an id, use `list_documents`; for the PDF, use `create_document_render`.  Returns `data`: the document's `document_type`, `number`, `status`, dates, `currency`, the `business_profile_id` and `customer_id` it uses, the full `data` it was created with (parties, line items, notes) and `totals`. The totals are the figures as stored — what was issued — and `totals_drift` is set only if today's calculation rules would give a different total. An id that does not exist, or belongs to another account, is a 404 `not_found`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.

try {
    $result = $apiInstance->getDocument($document_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->getDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\DocumentResponse**](../Model/DocumentResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `issueDocument()`

```php
issueDocument($document_id, $document_issue_request, $idempotency_key): \InvoicePDFs\Model\DocumentIssueResponse
```

Issue Document

Finalize, render and email a document in one call, and mark it sent once the email goes.  The one-step way to issue an invoice; the separate steps are `finalize_document`, `create_document_render`, `send_document` and `mark_sent`. Takes a `draft` or `finalized` document. `email` is required: pass the recipients (`to`, optional `cc`, `bcc`, `subject`, `message`) to email it, or `null` to finalize and render only. Recipients are not looked up from the customer. Emailing reaches a real person and cannot be recalled.  All of it happens or none of it does: if the render fails (a Factur-X that breaks the e-invoicing rules, say) the document stays as it was. A fresh PDF is rendered every time and counts one render against the monthly quota, and the email attaches exactly that PDF, followed by any files attached to the document (more than 20 MB of them is refused with 422). The email is queued and sent in the background, and the document is marked `sent` (firing `document.sent`) only once it has gone, so the answer shows it `finalized` and its last step `pending`. If the email fails for good, the document stays `finalized` and the delivery's `error_message` says why. Document types with no sent state (credit note, quote, receipt, purchase order, delivery note) are emailed but never marked sent; `steps` says what was done, what is pending and what was skipped.  Refused with 409 for a document already sent (use `send_document` to email it again), already emailed, paid, void or archived, one whose number is a copy's placeholder (`-COPY`), or one another request is issuing right now. Send an `Idempotency-Key` to retry safely: the same key replays the first answer rather than emailing twice.  Returns `data`: the `document` as it now stands, the `render` with its signed `download_url`, the queued `delivery` (or null), `emailed`, the `payee` the PDF tells the customer to pay, and `steps`. Read `payee` and the recipients back to whoever asked for this before relying on it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.
$document_issue_request = new \InvoicePDFs\Model\DocumentIssueRequest(); // \InvoicePDFs\Model\DocumentIssueRequest
$idempotency_key = 'idempotency_key_example'; // string | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.

try {
    $result = $apiInstance->issueDocument($document_id, $document_issue_request, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->issueDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |
| **document_issue_request** | [**\InvoicePDFs\Model\DocumentIssueRequest**](../Model/DocumentIssueRequest.md)|  | |
| **idempotency_key** | **string**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**\InvoicePDFs\Model\DocumentIssueResponse**](../Model/DocumentIssueResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listDocumentDeliveries()`

```php
listDocumentDeliveries($document_id, $limit, $cursor): \InvoicePDFs\Model\DeliveriesListResponse
```

List Document Deliveries

Every email delivery attempted for this document.  One row per attempt, newest first, including the ones that failed — which is where to look when a customer says the invoice never arrived.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.
$limit = 50; // int | How many items to return in this page. Fewer come back on the last page.
$cursor = 'cursor_example'; // string | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.

try {
    $result = $apiInstance->listDocumentDeliveries($document_id, $limit, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->listDocumentDeliveries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |
| **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **string**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |

### Return type

[**\InvoicePDFs\Model\DeliveriesListResponse**](../Model/DeliveriesListResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listDocuments()`

```php
listDocuments($limit, $cursor, $document_type, $status): \InvoicePDFs\Model\DocumentsListResponse
```

List Documents

List the stored documents on this account, newest first.  Use it to find a document's `id`, or to answer questions like \"which invoices are unpaid\" by filtering on `status` (`draft`, `finalized`, `sent`, `paid`, `void`, `archived`) and `document_type`. Every status is included unless you filter. For one document whose id you know, use `get_document`.  Returns `data`, a page of full document records — the same shape `get_document` returns, totals included — and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 50; // int | How many items to return in this page. Fewer come back on the last page.
$cursor = 'cursor_example'; // string | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
$document_type = 'document_type_example'; // string | Only documents of this type: `invoice`, `credit_note`, `debit_note`, `quote`, `receipt`, `proforma`, `purchase_order` or `delivery_note`.
$status = 'status_example'; // string | Only documents in this state: `draft`, `finalized`, `sent`, `paid`, `void` or `archived`.

try {
    $result = $apiInstance->listDocuments($limit, $cursor, $document_type, $status);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->listDocuments: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **string**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |
| **document_type** | **string**| Only documents of this type: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. | [optional] |
| **status** | **string**| Only documents in this state: &#x60;draft&#x60;, &#x60;finalized&#x60;, &#x60;sent&#x60;, &#x60;paid&#x60;, &#x60;void&#x60; or &#x60;archived&#x60;. | [optional] |

### Return type

[**\InvoicePDFs\Model\DocumentsListResponse**](../Model/DocumentsListResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `markPaid()`

```php
markPaid($document_id): \InvoicePDFs\Model\DocumentResponse
```

Mark Paid

Record that the document was paid in full.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.

try {
    $result = $apiInstance->markPaid($document_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->markPaid: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\DocumentResponse**](../Model/DocumentResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `markSent()`

```php
markSent($document_id): \InvoicePDFs\Model\DocumentResponse
```

Mark Sent

Record that the document reached the customer.  **This does not send anything** — it only moves the status, for when the document was delivered by some means of your own. Use `send_document` to have us email it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.

try {
    $result = $apiInstance->markSent($document_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->markSent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\DocumentResponse**](../Model/DocumentResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `markUnpaid()`

```php
markUnpaid($document_id): \InvoicePDFs\Model\DocumentResponse
```

Mark Unpaid

Undo `mark_paid`, returning the document to `sent`.  For a payment that was recorded in error or later reversed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.

try {
    $result = $apiInstance->markUnpaid($document_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->markUnpaid: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\DocumentResponse**](../Model/DocumentResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `renderDocument()`

```php
renderDocument($document_render_request, $idempotency_key): \InvoicePDFs\Model\RenderResponse
```

Render Document

Render a document supplied inline to a PDF, without saving the document.  Use it when you hold the document yourself: pass the whole document — seller, buyer, line items — in `data` and the design in `template`, with no customer, business profile or stored document needed. To render a document stored here, use `create_document_render`. `seller` and `buyer` keep their meaning on every type: a `purchase_order` is issued by its `buyer` and sent to its `seller`, the supplier. Each call counts one render against the monthly quota; at the limit it is refused with 429 `quota_exceeded`. Check a body first with `validate_document` or `calculate_document`, which cost nothing.  Returns JSON with the render's `id`, `status`, `download_url` — signed, so it needs no API key — and `expires_at`. Ask for the PDF bytes instead with `output.delivery: \"binary\"` or `Accept: application/pdf`. Invalid input is a 422 naming the field.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_render_request = new \InvoicePDFs\Model\DocumentRenderRequest(); // \InvoicePDFs\Model\DocumentRenderRequest
$idempotency_key = 'idempotency_key_example'; // string | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.

try {
    $result = $apiInstance->renderDocument($document_render_request, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->renderDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_render_request** | [**\InvoicePDFs\Model\DocumentRenderRequest**](../Model/DocumentRenderRequest.md)|  | |
| **idempotency_key** | **string**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**\InvoicePDFs\Model\RenderResponse**](../Model/RenderResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/pdf`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `restoreDocument()`

```php
restoreDocument($document_id): \InvoicePDFs\Model\DocumentResponse
```

Restore Document

Bring an archived document back to the status it was archived from.  A voided document comes back `void` and a paid one `paid`: archiving files a document away, it does not change what happened to it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.

try {
    $result = $apiInstance->restoreDocument($document_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->restoreDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\DocumentResponse**](../Model/DocumentResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `sendDocument()`

```php
sendDocument($document_id, $delivery_send_request): \InvoicePDFs\Model\DeliveryResponse
```

Send Document

Email a finalized document to its recipients, with its PDF attached.  Use it once a document is finalized. To finalize and send in one call, use `issue_document`. A `draft`, `void` or `archived` document is refused with 409. With `attach_pdf` true (the default) the final PDF is attached: the newest render made since the document was finalized, or, when there is none (only a draft preview, or no render at all), a fresh one made now, which counts one render against the monthly quota. A draft preview is never emailed. Send `attach_pdf: false` to email without a PDF. Files attached to the document (`create_document_attachment`) go with the email either way, after the PDF; more than 20 MB of them is refused with 422. Recipients are the `to` addresses you pass, not looked up from the customer. This emails a real person and cannot be recalled.  Returns 202 with `data`, the delivery in `queued`: the mail goes out in the background and is retried on a transient failure. Check the outcome later with `get_delivery`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.
$delivery_send_request = new \InvoicePDFs\Model\DeliverySendRequest(); // \InvoicePDFs\Model\DeliverySendRequest

try {
    $result = $apiInstance->sendDocument($document_id, $delivery_send_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->sendDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |
| **delivery_send_request** | [**\InvoicePDFs\Model\DeliverySendRequest**](../Model/DeliverySendRequest.md)|  | |

### Return type

[**\InvoicePDFs\Model\DeliveryResponse**](../Model/DeliveryResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateDocument()`

```php
updateDocument($document_id, $document_patch_request): \InvoicePDFs\Model\DocumentResponse
```

Update Document

Change a stored document while it is still a `draft`.  Use it to fix a draft before finalizing it. A document that has moved past `draft` is a record of what was issued and is refused with 409: to correct an issued invoice, issue a credit note instead. Only the fields you send change — omit one to leave it alone, send `null` to clear it — and a list you send, such as `line_items`, replaces the stored list whole. Totals are recomputed from the result.  Returns `data`, the document as it now stands, with its new `totals`. An unknown id is a 404.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.
$document_patch_request = new \InvoicePDFs\Model\DocumentPatchRequest(); // \InvoicePDFs\Model\DocumentPatchRequest

try {
    $result = $apiInstance->updateDocument($document_id, $document_patch_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->updateDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |
| **document_patch_request** | [**\InvoicePDFs\Model\DocumentPatchRequest**](../Model/DocumentPatchRequest.md)|  | |

### Return type

[**\InvoicePDFs\Model\DocumentResponse**](../Model/DocumentResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `validateDocument()`

```php
validateDocument($document_validate_request): \InvoicePDFs\Model\DocumentValidateResponse
```

Validate Document

Check that a document body is well-formed, without pricing, saving or rendering it.  Use it to test a payload before `render_document` — it is the cheapest of the three stateless operations and costs no render. It checks structure and arithmetic inputs: required fields, decimal strings, non-negative quantities. It does not check e-invoicing rules; use `validate_compliance` for those. For the totals, use `calculate_document`.  Returns `data: {\"valid\": true}` when the body is well-formed. When it is not, the answer is a 422 error naming the field and what is wrong with it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_validate_request = new \InvoicePDFs\Model\DocumentValidateRequest(); // \InvoicePDFs\Model\DocumentValidateRequest

try {
    $result = $apiInstance->validateDocument($document_validate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->validateDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_validate_request** | [**\InvoicePDFs\Model\DocumentValidateRequest**](../Model/DocumentValidateRequest.md)|  | |

### Return type

[**\InvoicePDFs\Model\DocumentValidateResponse**](../Model/DocumentValidateResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `voidDocument()`

```php
voidDocument($document_id): \InvoicePDFs\Model\DocumentResponse
```

Void Document

Cancel a document that was issued.  Voiding is how a finalized document is withdrawn, since it cannot be deleted. The PDF renders with a `VOID` mark from then on, so a copy already sent is distinguishable from the live one.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.

try {
    $result = $apiInstance->voidDocument($document_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->voidDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\DocumentResponse**](../Model/DocumentResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

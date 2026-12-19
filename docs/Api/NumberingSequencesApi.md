# InvoicePDFs\NumberingSequencesApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**consumeSequenceNumber()**](NumberingSequencesApi.md#consumeSequenceNumber) | **POST** /api/v1/numbering-sequences/{sequence_id}/next | Consume Sequence Number |
| [**createSequence()**](NumberingSequencesApi.md#createSequence) | **POST** /api/v1/numbering-sequences | Create Sequence |
| [**deleteSequence()**](NumberingSequencesApi.md#deleteSequence) | **DELETE** /api/v1/numbering-sequences/{sequence_id} | Delete Sequence |
| [**getSequence()**](NumberingSequencesApi.md#getSequence) | **GET** /api/v1/numbering-sequences/{sequence_id} | Get Sequence |
| [**listSequences()**](NumberingSequencesApi.md#listSequences) | **GET** /api/v1/numbering-sequences | List Sequences |
| [**previewSequence()**](NumberingSequencesApi.md#previewSequence) | **POST** /api/v1/numbering-sequences/{sequence_id}/preview | Preview Sequence |
| [**updateSequence()**](NumberingSequencesApi.md#updateSequence) | **PATCH** /api/v1/numbering-sequences/{sequence_id} | Update Sequence |


## `consumeSequenceNumber()`

```php
consumeSequenceNumber($sequence_id): \InvoicePDFs\Model\NumberingNextResponse
```

Consume Sequence Number

Consume and return the next number, incrementing the counter.  The sequence row is locked while the number is taken, so concurrent calls each get a different number. A number a document already holds is skipped, as when a document is numbered automatically, so the number returned is free to use.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\NumberingSequencesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$sequence_id = 'sequence_id_example'; // string | The numbering sequence's `id`, as returned when it was created or listed.

try {
    $result = $apiInstance->consumeSequenceNumber($sequence_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NumberingSequencesApi->consumeSequenceNumber: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **sequence_id** | **string**| The numbering sequence&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\NumberingNextResponse**](../Model/NumberingNextResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createSequence()`

```php
createSequence($numbering_sequence_create_request): \InvoicePDFs\Model\NumberingSequenceResponse
```

Create Sequence

Define how a document type's numbers are built.  A prefix, an optional date pattern, and a zero-padded counter — `INV-2026-0001`. `reset` decides whether the counter returns to one each year.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\NumberingSequencesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$numbering_sequence_create_request = new \InvoicePDFs\Model\NumberingSequenceCreateRequest(); // \InvoicePDFs\Model\NumberingSequenceCreateRequest

try {
    $result = $apiInstance->createSequence($numbering_sequence_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NumberingSequencesApi->createSequence: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **numbering_sequence_create_request** | [**\InvoicePDFs\Model\NumberingSequenceCreateRequest**](../Model/NumberingSequenceCreateRequest.md)|  | |

### Return type

[**\InvoicePDFs\Model\NumberingSequenceResponse**](../Model/NumberingSequenceResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSequence()`

```php
deleteSequence($sequence_id): \InvoicePDFs\Model\SimpleBoolResponse
```

Delete Sequence

Remove a numbering scheme.  Documents of that type then need their number supplied explicitly.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\NumberingSequencesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$sequence_id = 'sequence_id_example'; // string | The numbering sequence's `id`, as returned when it was created or listed.

try {
    $result = $apiInstance->deleteSequence($sequence_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NumberingSequencesApi->deleteSequence: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **sequence_id** | **string**| The numbering sequence&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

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

## `getSequence()`

```php
getSequence($sequence_id): \InvoicePDFs\Model\NumberingSequenceResponse
```

Get Sequence

One numbering sequence, including the number it will issue next.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\NumberingSequencesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$sequence_id = 'sequence_id_example'; // string | The numbering sequence's `id`, as returned when it was created or listed.

try {
    $result = $apiInstance->getSequence($sequence_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NumberingSequencesApi->getSequence: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **sequence_id** | **string**| The numbering sequence&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\NumberingSequenceResponse**](../Model/NumberingSequenceResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSequences()`

```php
listSequences($limit, $cursor): \InvoicePDFs\Model\NumberingSequencesListResponse
```

List Sequences

The numbering schemes that produce document numbers, newest first.  Each names the document type it numbers, so invoices and credit notes can run on separate counters.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\NumberingSequencesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 50; // int | How many items to return in this page. Fewer come back on the last page.
$cursor = 'cursor_example'; // string | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.

try {
    $result = $apiInstance->listSequences($limit, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NumberingSequencesApi->listSequences: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **string**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |

### Return type

[**\InvoicePDFs\Model\NumberingSequencesListResponse**](../Model/NumberingSequencesListResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `previewSequence()`

```php
previewSequence($sequence_id): \InvoicePDFs\Model\NumberingSequencePreviewResponse
```

Preview Sequence

Show the next number **without consuming it**.  Nothing is claimed, so calling this twice returns the same number and the number stays available. Use `consume_sequence_number` to take it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\NumberingSequencesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$sequence_id = 'sequence_id_example'; // string | The numbering sequence's `id`, as returned when it was created or listed.

try {
    $result = $apiInstance->previewSequence($sequence_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NumberingSequencesApi->previewSequence: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **sequence_id** | **string**| The numbering sequence&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\NumberingSequencePreviewResponse**](../Model/NumberingSequencePreviewResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSequence()`

```php
updateSequence($sequence_id, $numbering_sequence_patch_request): \InvoicePDFs\Model\NumberingSequenceResponse
```

Update Sequence

Change a numbering scheme.  Numbers already issued are not rewritten, so a change takes effect from the next document. Moving the counter backwards can collide with a number already used.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\NumberingSequencesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$sequence_id = 'sequence_id_example'; // string | The numbering sequence's `id`, as returned when it was created or listed.
$numbering_sequence_patch_request = new \InvoicePDFs\Model\NumberingSequencePatchRequest(); // \InvoicePDFs\Model\NumberingSequencePatchRequest

try {
    $result = $apiInstance->updateSequence($sequence_id, $numbering_sequence_patch_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NumberingSequencesApi->updateSequence: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **sequence_id** | **string**| The numbering sequence&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |
| **numbering_sequence_patch_request** | [**\InvoicePDFs\Model\NumberingSequencePatchRequest**](../Model/NumberingSequencePatchRequest.md)|  | |

### Return type

[**\InvoicePDFs\Model\NumberingSequenceResponse**](../Model/NumberingSequenceResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

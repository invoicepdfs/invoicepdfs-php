# InvoicePDFs\RecurringInvoicesApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**cancelRecurringInvoice()**](RecurringInvoicesApi.md#cancelRecurringInvoice) | **DELETE** /api/v1/recurring-invoices/{recurring_id} | Cancel Recurring Invoice |
| [**createRecurringInvoice()**](RecurringInvoicesApi.md#createRecurringInvoice) | **POST** /api/v1/recurring-invoices | Create Recurring Invoice |
| [**getRecurringInvoice()**](RecurringInvoicesApi.md#getRecurringInvoice) | **GET** /api/v1/recurring-invoices/{recurring_id} | Get Recurring Invoice |
| [**listGeneratedInvoices()**](RecurringInvoicesApi.md#listGeneratedInvoices) | **GET** /api/v1/recurring-invoices/{recurring_id}/invoices | List Generated Invoices |
| [**listRecurringInvoices()**](RecurringInvoicesApi.md#listRecurringInvoices) | **GET** /api/v1/recurring-invoices | List Recurring Invoices |
| [**pauseRecurringInvoice()**](RecurringInvoicesApi.md#pauseRecurringInvoice) | **POST** /api/v1/recurring-invoices/{recurring_id}/pause | Pause Recurring Invoice |
| [**resumeRecurringInvoice()**](RecurringInvoicesApi.md#resumeRecurringInvoice) | **POST** /api/v1/recurring-invoices/{recurring_id}/resume | Resume Recurring Invoice |
| [**updateRecurringInvoice()**](RecurringInvoicesApi.md#updateRecurringInvoice) | **PATCH** /api/v1/recurring-invoices/{recurring_id} | Update Recurring Invoice |


## `cancelRecurringInvoice()`

```php
cancelRecurringInvoice($recurring_id): \InvoicePDFs\Model\RecurringInvoiceResponse
```

Cancel Recurring Invoice

End a schedule permanently.  Terminal: it cannot be resumed or edited afterwards, and cancelling twice is refused with 409. To stop issuing temporarily, use `pause_recurring_invoice` instead.  Invoices already issued are left alone.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\RecurringInvoicesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$recurring_id = 'recurring_id_example'; // string | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.

try {
    $result = $apiInstance->cancelRecurringInvoice($recurring_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RecurringInvoicesApi->cancelRecurringInvoice: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **recurring_id** | **string**| The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\RecurringInvoiceResponse**](../Model/RecurringInvoiceResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createRecurringInvoice()`

```php
createRecurringInvoice($recurring_invoice_create_request): \InvoicePDFs\Model\RecurringInvoiceResponse
```

Create Recurring Invoice

Set up a schedule that issues an invoice on its own every period.  Use it for repeat billing — a monthly retainer, a yearly licence. It needs a `business_profile_id` and `customer_id`, and an `invoice_template` that every issued invoice copies. The schedule starts `active`: the first invoice is issued on `start_date` and then every `interval` periods of `frequency`, until `end_date` or `max_occurrences`. With `auto_finalize` each one is finalized as it is issued; otherwise it waits as a `draft`. Pause, resume or cancel it with `pause_recurring_invoice`, `resume_recurring_invoice` or `cancel_recurring_invoice`.  Returns `data`, the schedule with its `id` (starts `rinv_`) and `next_occurrence_date`. The invoices it issues are ordinary documents; read them with `list_generated_invoices`. An unknown profile or customer is a 404.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\RecurringInvoicesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$recurring_invoice_create_request = new \InvoicePDFs\Model\RecurringInvoiceCreateRequest(); // \InvoicePDFs\Model\RecurringInvoiceCreateRequest

try {
    $result = $apiInstance->createRecurringInvoice($recurring_invoice_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RecurringInvoicesApi->createRecurringInvoice: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **recurring_invoice_create_request** | [**\InvoicePDFs\Model\RecurringInvoiceCreateRequest**](../Model/RecurringInvoiceCreateRequest.md)|  | |

### Return type

[**\InvoicePDFs\Model\RecurringInvoiceResponse**](../Model/RecurringInvoiceResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRecurringInvoice()`

```php
getRecurringInvoice($recurring_id): \InvoicePDFs\Model\RecurringInvoiceResponse
```

Get Recurring Invoice

One recurring schedule by id.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\RecurringInvoicesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$recurring_id = 'recurring_id_example'; // string | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.

try {
    $result = $apiInstance->getRecurringInvoice($recurring_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RecurringInvoicesApi->getRecurringInvoice: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **recurring_id** | **string**| The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\RecurringInvoiceResponse**](../Model/RecurringInvoiceResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listGeneratedInvoices()`

```php
listGeneratedInvoices($recurring_id, $limit, $cursor): \InvoicePDFs\Model\DocumentsListResponse
```

List Generated Invoices

List the invoices one schedule has actually issued, newest first.  Use it to see what a schedule has billed so far. These are the documents it produced; `list_recurring_invoices` lists the schedules themselves. Each item is a full document record, the same shape `get_document` returns — number, status, dates and totals — so there is no need to fetch them one by one.  Returns `data`, a page of documents, and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page. An unknown schedule id is a 404.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\RecurringInvoicesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$recurring_id = 'recurring_id_example'; // string | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.
$limit = 50; // int | How many items to return in this page. Fewer come back on the last page.
$cursor = 'cursor_example'; // string | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.

try {
    $result = $apiInstance->listGeneratedInvoices($recurring_id, $limit, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RecurringInvoicesApi->listGeneratedInvoices: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **recurring_id** | **string**| The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. | |
| **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **string**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |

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

## `listRecurringInvoices()`

```php
listRecurringInvoices($limit, $cursor, $status): \InvoicePDFs\Model\RecurringInvoicesListResponse
```

List Recurring Invoices

List the recurring schedules on this account, newest first.  Use it to find a schedule's `id`, or to see which are `active`, `paused`, `cancelled` or `completed` (filter with `status`). These are the schedules, not the invoices they produce; for those, use `list_generated_invoices`.  Returns `data`, a page of schedules — each with its `frequency`, `next_occurrence_date`, `occurrences_created` and status — and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\RecurringInvoicesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 50; // int | How many items to return in this page. Fewer come back on the last page.
$cursor = 'cursor_example'; // string | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
$status = 'status_example'; // string | Only schedules in this state: `active`, `paused`, `cancelled` or `completed`.

try {
    $result = $apiInstance->listRecurringInvoices($limit, $cursor, $status);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RecurringInvoicesApi->listRecurringInvoices: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **string**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |
| **status** | **string**| Only schedules in this state: &#x60;active&#x60;, &#x60;paused&#x60;, &#x60;cancelled&#x60; or &#x60;completed&#x60;. | [optional] |

### Return type

[**\InvoicePDFs\Model\RecurringInvoicesListResponse**](../Model/RecurringInvoicesListResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `pauseRecurringInvoice()`

```php
pauseRecurringInvoice($recurring_id): \InvoicePDFs\Model\RecurringInvoiceResponse
```

Pause Recurring Invoice

Stop a schedule issuing invoices, for now.  Only an `active` schedule can be paused; anything else is refused with 409. Nothing already issued changes. Restart it with `resume_recurring_invoice`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\RecurringInvoicesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$recurring_id = 'recurring_id_example'; // string | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.

try {
    $result = $apiInstance->pauseRecurringInvoice($recurring_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RecurringInvoicesApi->pauseRecurringInvoice: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **recurring_id** | **string**| The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\RecurringInvoiceResponse**](../Model/RecurringInvoiceResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resumeRecurringInvoice()`

```php
resumeRecurringInvoice($recurring_id): \InvoicePDFs\Model\RecurringInvoiceResponse
```

Resume Recurring Invoice

Start a paused schedule issuing again.  Only a `paused` schedule can be resumed; anything else is refused with 409. A cancelled schedule cannot be brought back — create a new one. Resuming clears `status_reason`; if the schedule was paused because its invoice could not be made, fix that first (with `update_recurring_invoice`), or the next attempt pauses it again.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\RecurringInvoicesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$recurring_id = 'recurring_id_example'; // string | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.

try {
    $result = $apiInstance->resumeRecurringInvoice($recurring_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RecurringInvoicesApi->resumeRecurringInvoice: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **recurring_id** | **string**| The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\RecurringInvoiceResponse**](../Model/RecurringInvoiceResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateRecurringInvoice()`

```php
updateRecurringInvoice($recurring_id, $recurring_invoice_patch_request): \InvoicePDFs\Model\RecurringInvoiceResponse
```

Update Recurring Invoice

Change a recurring schedule.  Only the fields you send are changed. Refused with 409 once the schedule is cancelled, which is terminal. Invoices already issued are not revisited.  A new `frequency` or `interval` moves `next_occurrence_date`: it is counted from the last invoice issued, on the new rhythm, and never falls before today. An `end_date` before the scheduled occurrence, or a `max_occurrences` already reached, completes the schedule. A `numbering_sequence_id` must name one of your invoice sequences, or it is a 404 (unknown) or 422 (another document type).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\RecurringInvoicesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$recurring_id = 'recurring_id_example'; // string | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.
$recurring_invoice_patch_request = new \InvoicePDFs\Model\RecurringInvoicePatchRequest(); // \InvoicePDFs\Model\RecurringInvoicePatchRequest

try {
    $result = $apiInstance->updateRecurringInvoice($recurring_id, $recurring_invoice_patch_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RecurringInvoicesApi->updateRecurringInvoice: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **recurring_id** | **string**| The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. | |
| **recurring_invoice_patch_request** | [**\InvoicePDFs\Model\RecurringInvoicePatchRequest**](../Model/RecurringInvoicePatchRequest.md)|  | |

### Return type

[**\InvoicePDFs\Model\RecurringInvoiceResponse**](../Model/RecurringInvoiceResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

# InvoicePDFs\AuditLogApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAuditEvent()**](AuditLogApi.md#getAuditEvent) | **GET** /api/v1/audit-events/{audit_event_id} | Get Audit Event |
| [**listAuditEvents()**](AuditLogApi.md#listAuditEvents) | **GET** /api/v1/audit-events | List Audit Events |


## `getAuditEvent()`

```php
getAuditEvent($audit_event_id): \InvoicePDFs\Model\AuditEventResponse
```

Get Audit Event

One audit event by id.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\AuditLogApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$audit_event_id = 'audit_event_id_example'; // string | The audit event's `id`, from the audit event list.

try {
    $result = $apiInstance->getAuditEvent($audit_event_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuditLogApi->getAuditEvent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **audit_event_id** | **string**| The audit event&#39;s &#x60;id&#x60;, from the audit event list. | |

### Return type

[**\InvoicePDFs\Model\AuditEventResponse**](../Model/AuditEventResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAuditEvents()`

```php
listAuditEvents($limit, $cursor, $action, $resource_type, $resource_id): \InvoicePDFs\Model\AuditEventsListResponse
```

List Audit Events

Who changed what on this account, newest first.  Filter by `action`, `resource_type` and `resource_id` to follow a single object's history.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\AuditLogApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 50; // int | How many items to return in this page. Fewer come back on the last page.
$cursor = 'cursor_example'; // string | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
$action = 'action_example'; // string | Only events with this action, such as `customer.created` or `api_key.revoked`.
$resource_type = 'resource_type_example'; // string | Only events about this kind of object, such as `customer`.
$resource_id = 'resource_id_example'; // string | Only events about the object with this `id`.

try {
    $result = $apiInstance->listAuditEvents($limit, $cursor, $action, $resource_type, $resource_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuditLogApi->listAuditEvents: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **string**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |
| **action** | **string**| Only events with this action, such as &#x60;customer.created&#x60; or &#x60;api_key.revoked&#x60;. | [optional] |
| **resource_type** | **string**| Only events about this kind of object, such as &#x60;customer&#x60;. | [optional] |
| **resource_id** | **string**| Only events about the object with this &#x60;id&#x60;. | [optional] |

### Return type

[**\InvoicePDFs\Model\AuditEventsListResponse**](../Model/AuditEventsListResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

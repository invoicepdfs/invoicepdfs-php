# InvoicePDFs\LogsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**listLogs()**](LogsApi.md#listLogs) | **GET** /api/v1/logs | List Logs |


## `listLogs()`

```php
listLogs($status, $limit): \InvoicePDFs\Model\ApiRequestLogsListResponse
```

List Logs

Recent API requests made with your keys, newest first.  Method, path, status, duration and the request and response bodies, so you can see what an integration actually sent rather than what it meant to.  Filter to `success` or `error` with `status`. How long these are kept depends on the plan — `get_usage_limits` reports the retention.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\LogsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$status = ''; // string | `success` for requests answered below 400, `error` for 400 and above. Omit it for both.
$limit = 100; // int | How many items to return in this page. Fewer come back on the last page.

try {
    $result = $apiInstance->listLogs($status, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LogsApi->listLogs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **status** | **string**| &#x60;success&#x60; for requests answered below 400, &#x60;error&#x60; for 400 and above. Omit it for both. | [optional] [default to &#39;&#39;] |
| **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 100] |

### Return type

[**\InvoicePDFs\Model\ApiRequestLogsListResponse**](../Model/ApiRequestLogsListResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

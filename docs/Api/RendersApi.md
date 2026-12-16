# InvoicePDFs\RendersApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**downloadRender()**](RendersApi.md#downloadRender) | **GET** /api/v1/renders/{render_id}/download | Download Render |
| [**getRender()**](RendersApi.md#getRender) | **GET** /api/v1/renders/{render_id} | Get Render |


## `downloadRender()`

```php
downloadRender($render_id, $token): \SplFileObject
```

Download Render

Fetch the PDF, by signature or by API key.  Two ways in, and the signature is checked *first* — before the row is looked up — so a forged token cannot be used to tell a real render id from an invented one. It also means the token path costs no auth work at all, which matters because this is the one endpoint a browser hits directly.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\RendersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$render_id = 'render_id_example'; // string | The render's `id`, as returned when the render was requested.
$token = 'token_example'; // string | The signature from this render's `download_url`. Present it and no API key is needed — that is what makes the URL a link. Omit it and the request authenticates normally.

try {
    $result = $apiInstance->downloadRender($render_id, $token);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RendersApi->downloadRender: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **render_id** | **string**| The render&#39;s &#x60;id&#x60;, as returned when the render was requested. | |
| **token** | **string**| The signature from this render&#39;s &#x60;download_url&#x60;. Present it and no API key is needed — that is what makes the URL a link. Omit it and the request authenticates normally. | [optional] |

### Return type

**\SplFileObject**

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/pdf`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRender()`

```php
getRender($render_id): \InvoicePDFs\Model\RenderResponse
```

Get Render

Fetch one render by its id: its status, totals, and how to download it.  Use it to follow a render that was started asynchronously, or to get a fresh look at one made earlier. The `id` is the one returned when the render was requested. Poll every second or two until `status` is `completed` or `failed`.  Returns `data`, the render: `status`, `document_type`, `template_id`, `format`, the `calculation` it printed, and — once `completed` — a signed `download_url` that needs no API key, valid until `expires_at`. Both are `null` before then, and a `failed` render carries a `failure` saying why. An unknown id is a 404.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\RendersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$render_id = 'render_id_example'; // string | The render's `id`, as returned when the render was requested.

try {
    $result = $apiInstance->getRender($render_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RendersApi->getRender: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **render_id** | **string**| The render&#39;s &#x60;id&#x60;, as returned when the render was requested. | |

### Return type

[**\InvoicePDFs\Model\RenderResponse**](../Model/RenderResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

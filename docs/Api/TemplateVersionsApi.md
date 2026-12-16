# InvoicePDFs\TemplateVersionsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createTemplateVersion()**](TemplateVersionsApi.md#createTemplateVersion) | **POST** /api/v1/templates/{template_id}/versions | Create Template Version |
| [**getTemplateVersion()**](TemplateVersionsApi.md#getTemplateVersion) | **GET** /api/v1/templates/{template_id}/versions/{version} | Get Template Version |
| [**listTemplateVersions()**](TemplateVersionsApi.md#listTemplateVersions) | **GET** /api/v1/templates/{template_id}/versions | List Template Versions |
| [**restoreTemplateVersion()**](TemplateVersionsApi.md#restoreTemplateVersion) | **POST** /api/v1/templates/{template_id}/versions/{version}/restore | Restore Template Version |


## `createTemplateVersion()`

```php
createTemplateVersion($template_id, $template_version_create_request): \InvoicePDFs\Model\TemplateVersionResponse
```

Create Template Version

Snapshot a template's current configuration as a new version.  A document can pin a version, so a render months later reproduces the design that was live when it was issued rather than today's.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\TemplateVersionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$template_id = 'template_id_example'; // string | The template's `id`: a built-in one such as `tpl_classic`, or the `id` of a custom template you created.
$template_version_create_request = new \InvoicePDFs\Model\TemplateVersionCreateRequest(); // \InvoicePDFs\Model\TemplateVersionCreateRequest

try {
    $result = $apiInstance->createTemplateVersion($template_id, $template_version_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TemplateVersionsApi->createTemplateVersion: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **template_id** | **string**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_classic&#x60;, or the &#x60;id&#x60; of a custom template you created. | |
| **template_version_create_request** | [**\InvoicePDFs\Model\TemplateVersionCreateRequest**](../Model/TemplateVersionCreateRequest.md)|  | |

### Return type

[**\InvoicePDFs\Model\TemplateVersionResponse**](../Model/TemplateVersionResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getTemplateVersion()`

```php
getTemplateVersion($template_id, $version): \InvoicePDFs\Model\TemplateVersionResponse
```

Get Template Version

One version's stored configuration.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\TemplateVersionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$template_id = 'template_id_example'; // string | The template's `id`: a built-in one such as `tpl_classic`, or the `id` of a custom template you created.
$version = 56; // int | The template version's number, from the template's version list.

try {
    $result = $apiInstance->getTemplateVersion($template_id, $version);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TemplateVersionsApi->getTemplateVersion: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **template_id** | **string**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_classic&#x60;, or the &#x60;id&#x60; of a custom template you created. | |
| **version** | **int**| The template version&#39;s number, from the template&#39;s version list. | |

### Return type

[**\InvoicePDFs\Model\TemplateVersionResponse**](../Model/TemplateVersionResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listTemplateVersions()`

```php
listTemplateVersions($template_id): \InvoicePDFs\Model\TemplateVersionsListResponse
```

List Template Versions

Every published version of a custom template, newest first.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\TemplateVersionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$template_id = 'template_id_example'; // string | The template's `id`: a built-in one such as `tpl_classic`, or the `id` of a custom template you created.

try {
    $result = $apiInstance->listTemplateVersions($template_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TemplateVersionsApi->listTemplateVersions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **template_id** | **string**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_classic&#x60;, or the &#x60;id&#x60; of a custom template you created. | |

### Return type

[**\InvoicePDFs\Model\TemplateVersionsListResponse**](../Model/TemplateVersionsListResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `restoreTemplateVersion()`

```php
restoreTemplateVersion($template_id, $version): \InvoicePDFs\Model\TemplateVersionResponse
```

Restore Template Version

Put a template back to the config a version recorded.  The template moves; the version does not. Restoring v1 over v3's config does not delete v3 or renumber anything — the next snapshot is v4, and the history stays a record of what happened rather than a record of the last decision. Take a version first if the config being replaced is worth keeping.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\TemplateVersionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$template_id = 'template_id_example'; // string | The template's `id`: a built-in one such as `tpl_classic`, or the `id` of a custom template you created.
$version = 56; // int | The template version's number, from the template's version list.

try {
    $result = $apiInstance->restoreTemplateVersion($template_id, $version);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TemplateVersionsApi->restoreTemplateVersion: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **template_id** | **string**| The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_classic&#x60;, or the &#x60;id&#x60; of a custom template you created. | |
| **version** | **int**| The template version&#39;s number, from the template&#39;s version list. | |

### Return type

[**\InvoicePDFs\Model\TemplateVersionResponse**](../Model/TemplateVersionResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

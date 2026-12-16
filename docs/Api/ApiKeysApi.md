# InvoicePDFs\ApiKeysApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createApiKey()**](ApiKeysApi.md#createApiKey) | **POST** /api/v1/api-keys | Create Api Key |
| [**getApiKey()**](ApiKeysApi.md#getApiKey) | **GET** /api/v1/api-keys/{api_key_id} | Get Api Key |
| [**listApiKeys()**](ApiKeysApi.md#listApiKeys) | **GET** /api/v1/api-keys | List Api Keys |
| [**revokeApiKey()**](ApiKeysApi.md#revokeApiKey) | **DELETE** /api/v1/api-keys/{api_key_id} | Revoke Api Key |
| [**rotateApiKey()**](ApiKeysApi.md#rotateApiKey) | **POST** /api/v1/api-keys/{api_key_id}/rotate | Rotate Api Key |
| [**updateApiKey()**](ApiKeysApi.md#updateApiKey) | **PATCH** /api/v1/api-keys/{api_key_id} | Update Api Key |


## `createApiKey()`

```php
createApiKey($api_key_create_request): \InvoicePDFs\Model\ApiKeyCreateResponse
```

Create Api Key

Create an API key and return it once.  The response is the only place the key appears — it is stored hashed, so a lost key cannot be recovered, only replaced.  Keys are not scoped: any key can do anything this account can, including creating further keys and deleting data. Treat one as a full credential.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\ApiKeysApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$api_key_create_request = new \InvoicePDFs\Model\ApiKeyCreateRequest(); // \InvoicePDFs\Model\ApiKeyCreateRequest

try {
    $result = $apiInstance->createApiKey($api_key_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ApiKeysApi->createApiKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **api_key_create_request** | [**\InvoicePDFs\Model\ApiKeyCreateRequest**](../Model/ApiKeyCreateRequest.md)|  | |

### Return type

[**\InvoicePDFs\Model\ApiKeyCreateResponse**](../Model/ApiKeyCreateResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getApiKey()`

```php
getApiKey($api_key_id): \InvoicePDFs\Model\ApiKeyDetailResponse
```

Get Api Key

One API key's details by id, without the key itself.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\ApiKeysApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$api_key_id = 'api_key_id_example'; // string | The API key's `id` — not the secret key itself — as returned when it was created or listed.

try {
    $result = $apiInstance->getApiKey($api_key_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ApiKeysApi->getApiKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **api_key_id** | **string**| The API key&#39;s &#x60;id&#x60; — not the secret key itself — as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\ApiKeyDetailResponse**](../Model/ApiKeyDetailResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listApiKeys()`

```php
listApiKeys(): \InvoicePDFs\Model\ApiKeyListResponse
```

List Api Keys

Every API key on the account, including revoked ones.  Shows only the last four characters: the key itself is stored hashed and cannot be recovered.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\ApiKeysApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listApiKeys();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ApiKeysApi->listApiKeys: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\InvoicePDFs\Model\ApiKeyListResponse**](../Model/ApiKeyListResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `revokeApiKey()`

```php
revokeApiKey($api_key_id): \InvoicePDFs\Model\ApiKeyRevokeResponse
```

Revoke Api Key

Stop an API key working, permanently.  Takes effect immediately and cannot be undone — issue a new key with `create_api_key` instead. The record is kept, so the key still appears in `list_api_keys` with a revoked date and the audit log stays readable.  Revoking an already-revoked key succeeds and changes nothing.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\ApiKeysApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$api_key_id = 'api_key_id_example'; // string | The API key's `id` — not the secret key itself — as returned when it was created or listed.

try {
    $result = $apiInstance->revokeApiKey($api_key_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ApiKeysApi->revokeApiKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **api_key_id** | **string**| The API key&#39;s &#x60;id&#x60; — not the secret key itself — as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\ApiKeyRevokeResponse**](../Model/ApiKeyRevokeResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `rotateApiKey()`

```php
rotateApiKey($api_key_id): \InvoicePDFs\Model\ApiKeyRotateResponse
```

Rotate Api Key

Revoke the existing key and create a new one with the same name.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\ApiKeysApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$api_key_id = 'api_key_id_example'; // string | The API key's `id` — not the secret key itself — as returned when it was created or listed.

try {
    $result = $apiInstance->rotateApiKey($api_key_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ApiKeysApi->rotateApiKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **api_key_id** | **string**| The API key&#39;s &#x60;id&#x60; — not the secret key itself — as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\ApiKeyRotateResponse**](../Model/ApiKeyRotateResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateApiKey()`

```php
updateApiKey($api_key_id, $api_key_patch_request): \InvoicePDFs\Model\ApiKeyDetailResponse
```

Update Api Key

Rename an API key.  The key itself is unchanged and keeps working. To replace the secret while keeping the record, use `rotate_api_key`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\ApiKeysApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$api_key_id = 'api_key_id_example'; // string | The API key's `id` — not the secret key itself — as returned when it was created or listed.
$api_key_patch_request = new \InvoicePDFs\Model\ApiKeyPatchRequest(); // \InvoicePDFs\Model\ApiKeyPatchRequest

try {
    $result = $apiInstance->updateApiKey($api_key_id, $api_key_patch_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ApiKeysApi->updateApiKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **api_key_id** | **string**| The API key&#39;s &#x60;id&#x60; — not the secret key itself — as returned when it was created or listed. | |
| **api_key_patch_request** | [**\InvoicePDFs\Model\ApiKeyPatchRequest**](../Model/ApiKeyPatchRequest.md)|  | |

### Return type

[**\InvoicePDFs\Model\ApiKeyDetailResponse**](../Model/ApiKeyDetailResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

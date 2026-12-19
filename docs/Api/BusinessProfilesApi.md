# InvoicePDFs\BusinessProfilesApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createBusinessProfile()**](BusinessProfilesApi.md#createBusinessProfile) | **POST** /api/v1/business-profiles | Create Business Profile |
| [**deleteBusinessProfile()**](BusinessProfilesApi.md#deleteBusinessProfile) | **DELETE** /api/v1/business-profiles/{business_profile_id} | Delete Business Profile |
| [**getBusinessProfile()**](BusinessProfilesApi.md#getBusinessProfile) | **GET** /api/v1/business-profiles/{business_profile_id} | Get Business Profile |
| [**listBusinessProfiles()**](BusinessProfilesApi.md#listBusinessProfiles) | **GET** /api/v1/business-profiles | List Business Profiles |
| [**updateBusinessProfile()**](BusinessProfilesApi.md#updateBusinessProfile) | **PATCH** /api/v1/business-profiles/{business_profile_id} | Update Business Profile |


## `createBusinessProfile()`

```php
createBusinessProfile($business_profile_create, $idempotency_key): \InvoicePDFs\Model\BusinessProfileResponse
```

Create Business Profile

Create an identity to issue documents as — the seller — and return it with its `id`.  Do this once, before the first stored document: creating a document or a recurring schedule needs a `business_profile_id`. Check `list_business_profiles` first; every call creates a new profile. Stateless rendering does not need one — it takes the seller inline.  Only `legal_name` is required. `legal_name`, `tax_id`, address and bank details are what prints as the issuer and what an e-invoicing ruleset checks. Every field can be changed later with `update_business_profile`. Send an `Idempotency-Key` to make a retry safe.  Returns `data`, the stored profile, whose `id` (starts `biz_`) is the `business_profile_id` to pass on.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\BusinessProfilesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$business_profile_create = new \InvoicePDFs\Model\BusinessProfileCreate(); // \InvoicePDFs\Model\BusinessProfileCreate
$idempotency_key = 'idempotency_key_example'; // string | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.

try {
    $result = $apiInstance->createBusinessProfile($business_profile_create, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BusinessProfilesApi->createBusinessProfile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **business_profile_create** | [**\InvoicePDFs\Model\BusinessProfileCreate**](../Model/BusinessProfileCreate.md)|  | |
| **idempotency_key** | **string**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**\InvoicePDFs\Model\BusinessProfileResponse**](../Model/BusinessProfileResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteBusinessProfile()`

```php
deleteBusinessProfile($business_profile_id): \InvoicePDFs\Model\SimpleBoolResponse
```

Delete Business Profile

Remove a business profile.  `409` if any document was issued under it, naming what still points at it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\BusinessProfilesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$business_profile_id = 'business_profile_id_example'; // string | The business profile's `id` (starts `biz_`), as returned when it was created or listed.

try {
    $result = $apiInstance->deleteBusinessProfile($business_profile_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BusinessProfilesApi->deleteBusinessProfile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **business_profile_id** | **string**| The business profile&#39;s &#x60;id&#x60; (starts &#x60;biz_&#x60;), as returned when it was created or listed. | |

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

## `getBusinessProfile()`

```php
getBusinessProfile($business_profile_id): \InvoicePDFs\Model\BusinessProfileResponse
```

Get Business Profile

One business profile.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\BusinessProfilesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$business_profile_id = 'business_profile_id_example'; // string | The business profile's `id` (starts `biz_`), as returned when it was created or listed.

try {
    $result = $apiInstance->getBusinessProfile($business_profile_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BusinessProfilesApi->getBusinessProfile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **business_profile_id** | **string**| The business profile&#39;s &#x60;id&#x60; (starts &#x60;biz_&#x60;), as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\BusinessProfileResponse**](../Model/BusinessProfileResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listBusinessProfiles()`

```php
listBusinessProfiles($limit, $cursor, $search): \InvoicePDFs\Model\BusinessProfilesListResponse
```

List Business Profiles

List the identities you issue documents as — the seller side — newest first.  Use it to find the `business_profile_id` that creating a document or a recurring schedule needs; create one with `create_business_profile` if the list is empty, and `search` by name to find a particular one. One profile per entity you bill from: two trading names or two tax registrations need two. How documents look is a branding profile, not this.  Returns `data`, a page of full profiles (legal name, tax id, address, bank account, electronic address), and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\BusinessProfilesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 50; // int | How many items to return in this page. Fewer come back on the last page.
$cursor = 'cursor_example'; // string | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
$search = 'search_example'; // string | Only profiles whose name, legal name, email or tax id contains this text, ignoring case. Use it to check whether a profile exists before creating one. Omit it to list every profile.

try {
    $result = $apiInstance->listBusinessProfiles($limit, $cursor, $search);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BusinessProfilesApi->listBusinessProfiles: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **string**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |
| **search** | **string**| Only profiles whose name, legal name, email or tax id contains this text, ignoring case. Use it to check whether a profile exists before creating one. Omit it to list every profile. | [optional] |

### Return type

[**\InvoicePDFs\Model\BusinessProfilesListResponse**](../Model/BusinessProfilesListResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateBusinessProfile()`

```php
updateBusinessProfile($business_profile_id, $business_profile_patch, $idempotency_key): \InvoicePDFs\Model\BusinessProfileResponse
```

Update Business Profile

Change a business profile.  Only the fields you send are changed. Documents already issued keep the issuer details they carried at the time.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\BusinessProfilesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$business_profile_id = 'business_profile_id_example'; // string | The business profile's `id` (starts `biz_`), as returned when it was created or listed.
$business_profile_patch = new \InvoicePDFs\Model\BusinessProfilePatch(); // \InvoicePDFs\Model\BusinessProfilePatch
$idempotency_key = 'idempotency_key_example'; // string | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.

try {
    $result = $apiInstance->updateBusinessProfile($business_profile_id, $business_profile_patch, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BusinessProfilesApi->updateBusinessProfile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **business_profile_id** | **string**| The business profile&#39;s &#x60;id&#x60; (starts &#x60;biz_&#x60;), as returned when it was created or listed. | |
| **business_profile_patch** | [**\InvoicePDFs\Model\BusinessProfilePatch**](../Model/BusinessProfilePatch.md)|  | |
| **idempotency_key** | **string**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**\InvoicePDFs\Model\BusinessProfileResponse**](../Model/BusinessProfileResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

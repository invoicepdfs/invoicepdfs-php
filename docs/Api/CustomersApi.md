# InvoicePDFs\CustomersApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createCustomer()**](CustomersApi.md#createCustomer) | **POST** /api/v1/customers | Create Customer |
| [**deleteCustomer()**](CustomersApi.md#deleteCustomer) | **DELETE** /api/v1/customers/{customer_id} | Delete Customer |
| [**getCustomer()**](CustomersApi.md#getCustomer) | **GET** /api/v1/customers/{customer_id} | Get Customer |
| [**listCustomers()**](CustomersApi.md#listCustomers) | **GET** /api/v1/customers | List Customers |
| [**updateCustomer()**](CustomersApi.md#updateCustomer) | **PATCH** /api/v1/customers/{customer_id} | Update Customer |


## `createCustomer()`

```php
createCustomer($customer_create, $idempotency_key): \InvoicePDFs\Model\CustomerResponse
```

Create Customer

Store a new customer you can bill repeatedly, and return it with its `id`.  Use it before creating a stored document or a recurring schedule, which take a `customer_id`. Stateless rendering does not need one — it takes the buyer inline. Every call creates a new customer; nothing is matched on name or email, so check `list_customers` first, and send an `Idempotency-Key` to make a retry safe. To change a customer use `update_customer`.  Only `name` is required. `tax_id` and `electronic_address` are what e-invoicing needs — a buyer VAT number and the Peppol identifier a receiver is addressed by — and neither is needed for a plain PDF.  Returns `data`, the stored customer, whose `id` (starts `cus_`) is the `customer_id` to pass on.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\CustomersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customer_create = new \InvoicePDFs\Model\CustomerCreate(); // \InvoicePDFs\Model\CustomerCreate
$idempotency_key = 'idempotency_key_example'; // string | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.

try {
    $result = $apiInstance->createCustomer($customer_create, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CustomersApi->createCustomer: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customer_create** | [**\InvoicePDFs\Model\CustomerCreate**](../Model/CustomerCreate.md)|  | |
| **idempotency_key** | **string**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**\InvoicePDFs\Model\CustomerResponse**](../Model/CustomerResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteCustomer()`

```php
deleteCustomer($customer_id): \InvoicePDFs\Model\SimpleBoolResponse
```

Delete Customer

Remove a customer.  `409` if any document still references them, naming what does. History is kept rather than rewritten.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\CustomersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customer_id = 'customer_id_example'; // string | The customer's `id` (starts `cus_`), as returned when it was created or listed.

try {
    $result = $apiInstance->deleteCustomer($customer_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CustomersApi->deleteCustomer: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customer_id** | **string**| The customer&#39;s &#x60;id&#x60; (starts &#x60;cus_&#x60;), as returned when it was created or listed. | |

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

## `getCustomer()`

```php
getCustomer($customer_id): \InvoicePDFs\Model\CustomerResponse
```

Get Customer

Fetch one stored customer by its id.  Use it to read a customer's current details — for example the email to send a document to. To find an id, use `list_customers`; to change a customer, use `update_customer`.  Returns `data`, the customer as stored: `name`, `contact_name`, `email`, `phone`, `tax_id`, `billing_address`, `shipping_address`, `electronic_address` and `metadata`, with its `id`, `created_at` and `updated_at`. An id that does not exist, or belongs to another account, is a 404 `not_found`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\CustomersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customer_id = 'customer_id_example'; // string | The customer's `id` (starts `cus_`), as returned when it was created or listed.

try {
    $result = $apiInstance->getCustomer($customer_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CustomersApi->getCustomer: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customer_id** | **string**| The customer&#39;s &#x60;id&#x60; (starts &#x60;cus_&#x60;), as returned when it was created or listed. | |

### Return type

[**\InvoicePDFs\Model\CustomerResponse**](../Model/CustomerResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listCustomers()`

```php
listCustomers($limit, $cursor, $search): \InvoicePDFs\Model\CustomersListResponse
```

List Customers

List the people and companies you bill, newest first.  Use it to find a customer's `id` before creating a document or schedule for them, or to check whether a customer already exists before creating one — pass `search` with their name or email rather than paging through them all. For a single customer whose id you know, `get_customer` is cheaper.  Returns `data`, a page of full customer records — the same shape `get_customer` returns — and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\CustomersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 50; // int | How many items to return in this page. Fewer come back on the last page.
$cursor = 'cursor_example'; // string | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
$search = 'search_example'; // string | Only customers whose name, contact name, email or tax id contains this text, ignoring case — `acme` finds `Acme Corp` and `billing@acme.com`. Use it to check whether a customer exists before creating one. Omit it to list every customer.

try {
    $result = $apiInstance->listCustomers($limit, $cursor, $search);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CustomersApi->listCustomers: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **string**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |
| **search** | **string**| Only customers whose name, contact name, email or tax id contains this text, ignoring case — &#x60;acme&#x60; finds &#x60;Acme Corp&#x60; and &#x60;billing@acme.com&#x60;. Use it to check whether a customer exists before creating one. Omit it to list every customer. | [optional] |

### Return type

[**\InvoicePDFs\Model\CustomersListResponse**](../Model/CustomersListResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateCustomer()`

```php
updateCustomer($customer_id, $customer_patch, $idempotency_key): \InvoicePDFs\Model\CustomerResponse
```

Update Customer

Change the details of a stored customer.  Use it to correct or complete a customer — an address, a VAT number, a Peppol address — rather than creating a second one. Only the fields you send change: omit one to leave it alone, send `null` to clear it. An address or other object you send replaces the stored one whole. Documents already created keep the details they were issued with; this does not rewrite them.  Returns `data`, the customer as it now stands. An unknown id is a 404 `not_found`. Send an `Idempotency-Key` to make a retry safe.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\CustomersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customer_id = 'customer_id_example'; // string | The customer's `id` (starts `cus_`), as returned when it was created or listed.
$customer_patch = new \InvoicePDFs\Model\CustomerPatch(); // \InvoicePDFs\Model\CustomerPatch
$idempotency_key = 'idempotency_key_example'; // string | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.

try {
    $result = $apiInstance->updateCustomer($customer_id, $customer_patch, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CustomersApi->updateCustomer: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customer_id** | **string**| The customer&#39;s &#x60;id&#x60; (starts &#x60;cus_&#x60;), as returned when it was created or listed. | |
| **customer_patch** | [**\InvoicePDFs\Model\CustomerPatch**](../Model/CustomerPatch.md)|  | |
| **idempotency_key** | **string**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**\InvoicePDFs\Model\CustomerResponse**](../Model/CustomerResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

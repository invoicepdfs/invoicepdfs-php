# InvoicePDFs\ComplianceApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**downloadDocumentXml()**](ComplianceApi.md#downloadDocumentXml) | **GET** /api/v1/documents/{document_id}/xml | Download Document Xml |
| [**renderDocumentXml()**](ComplianceApi.md#renderDocumentXml) | **POST** /api/v1/documents/xml | Render Document Xml |
| [**validateCompliance()**](ComplianceApi.md#validateCompliance) | **POST** /api/v1/documents/validate-compliance | Validate Compliance |


## `downloadDocumentXml()`

```php
downloadDocumentXml($document_id, $profile): string
```

Download Document Xml

The e-invoicing XML for a document already stored here.  Use it to get the file to send through a Peppol access point or to a German public buyer. The XML is only produced for a document that passes the `profile`'s check, the one `validate_compliance` runs on the document's `data`; warnings do not block.  Returns the XML itself (`application/xml`), named after the document number and profile. A document that fails the check is a 422 `compliance_failed` producing no XML, whose `details` list every fatal violation (`rule`, `path`, `message`, `severity`, `ruleset`). Any other 422 explains a refusal: an unknown `profile`, a document type with no e-invoice form, or a document that states no `tax_scheme`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\ComplianceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_id = 'document_id_example'; // string | The document's `id`, as returned when it was created or listed.
$profile = peppol_bis_billing_3; // string | Which ruleset to write this against. No default: a document valid under one can be rejected by another, so the choice is the request.

try {
    $result = $apiInstance->downloadDocumentXml($document_id, $profile);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ComplianceApi->downloadDocumentXml: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_id** | **string**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |
| **profile** | **string**| Which ruleset to write this against. No default: a document valid under one can be rejected by another, so the choice is the request. | |

### Return type

**string**

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/xml`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `renderDocumentXml()`

```php
renderDocumentXml($document_compliance_request): string
```

Render Document Xml

Produce the e-invoicing XML for a document supplied inline, without saving a document.  Use it to get the file to send through a Peppol access point or to a German public buyer. Takes the same body as `validate_compliance` and runs the same check: the XML is only produced for a document that passes it. Warnings do not block. For a document stored here, use `download_document_xml`.  The syntax follows from `profile` — UBL for Peppol BIS and `xrechnung_ubl`, CII for Factur-X and `xrechnung_cii` — so it is not a separate input.  Returns the XML itself (`application/xml`), named after the document number and profile. A document that fails the check is a 422 `compliance_failed` producing no XML, whose `details` list every fatal violation (`rule`, `path`, `message`, `severity`, `ruleset`). Any other 422 explains a refusal: an unknown `profile`, a `document_type` with no e-invoice form (invoices and credit notes have one), a document that states no `tax_scheme`, or invalid arithmetic.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\ComplianceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_compliance_request = new \InvoicePDFs\Model\DocumentComplianceRequest(); // \InvoicePDFs\Model\DocumentComplianceRequest

try {
    $result = $apiInstance->renderDocumentXml($document_compliance_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ComplianceApi->renderDocumentXml: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_compliance_request** | [**\InvoicePDFs\Model\DocumentComplianceRequest**](../Model/DocumentComplianceRequest.md)|  | |

### Return type

**string**

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/xml`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `validateCompliance()`

```php
validateCompliance($document_compliance_request): \InvoicePDFs\Model\DocumentComplianceResponse
```

Validate Compliance

Check a document against an e-invoicing ruleset, without rendering it or saving a document.  Use it before sending an e-invoice — Peppol, XRechnung, Factur-X — and before `render_document` with `format: facturx_pdf`, which refuses a document that fails. It costs no render and creates no document, so check every document. Like every API call, the request and response are kept in your account's API log. Takes the same body as `render_document_xml`, which produces the XML once this passes. For structure only, `validate_document` is cheaper.  Two tiers run. The mandatory-field check names a field of the request to change; Schematron then serializes the document and runs the published rules at the version in `ruleset_version` — the artefacts an access point runs — so a finding quotes the rule id a rejection notice would quote.  Returns `data`: `valid` (nothing fatal found), `fully_checked` (every ruleset ran), `rulesets` (what ran), `in_scope`, and `violations`, each with `rule`, `path`, `message`, `severity` and `ruleset`; warnings do not make a document invalid. An unknown `profile` is a 422 listing the valid ones, as is a body whose arithmetic is invalid.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = InvoicePDFs\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new InvoicePDFs\Api\ComplianceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_compliance_request = new \InvoicePDFs\Model\DocumentComplianceRequest(); // \InvoicePDFs\Model\DocumentComplianceRequest

try {
    $result = $apiInstance->validateCompliance($document_compliance_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ComplianceApi->validateCompliance: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_compliance_request** | [**\InvoicePDFs\Model\DocumentComplianceRequest**](../Model/DocumentComplianceRequest.md)|  | |

### Return type

[**\InvoicePDFs\Model\DocumentComplianceResponse**](../Model/DocumentComplianceResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

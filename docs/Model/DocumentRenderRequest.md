# # DocumentRenderRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_type** | **string** | Which kind of document: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. Types differ in title and labels, not in the shape of &#x60;data&#x60;. | [optional] [default to 'invoice']
**schema_version** | **string** | Accepted for compatibility and changes nothing: &#x60;1.0&#x60; is the only version. | [optional] [default to '1.0']
**data** | [**\InvoicePDFs\Model\DocumentInvoiceDataInput**](DocumentInvoiceDataInput.md) |  |
**template** | [**\InvoicePDFs\Model\DocumentTemplateRef**](DocumentTemplateRef.md) |  |
**output** | [**\InvoicePDFs\Model\DocumentOutputOptions**](DocumentOutputOptions.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

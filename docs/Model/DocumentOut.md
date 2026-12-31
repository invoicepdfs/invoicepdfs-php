# # DocumentOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  |
**document_type** | **string** |  |
**number** | **string** |  |
**status** | [**\InvoicePDFs\Model\DocumentStatus**](DocumentStatus.md) |  |
**issue_date** | **\DateTime** |  |
**due_date** | **\DateTime** |  | [optional]
**currency** | **string** |  |
**locale** | **string** |  | [optional]
**business_profile_id** | **string** |  |
**customer_id** | **string** |  |
**source_document_id** | **string** |  | [optional]
**reason** | **string** |  | [optional]
**template_id** | **string** | The design it prints with. |
**template_version** | **int** |  | [optional]
**data** | **array<string,mixed>** | The document&#39;s content, in the shape &#x60;data&#x60; takes on the stateless endpoints such as &#x60;POST /documents/calculate&#x60; and &#x60;POST /documents/validate-compliance&#x60;, so it can be sent to them as is. Its state is on the document itself: &#x60;status&#x60;, &#x60;locale&#x60;, &#x60;source_document_id&#x60;. |
**totals** | [**\InvoicePDFs\Model\InvoiceTotalsOut**](InvoiceTotalsOut.md) |  |
**created_at** | **string** |  |
**updated_at** | **string** |  |
**finalized_at** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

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
**data** | **array<string,mixed>** |  |
**totals** | [**\InvoicePDFs\Model\InvoiceTotalsOut**](InvoiceTotalsOut.md) |  |
**created_at** | **string** |  |
**updated_at** | **string** |  |
**finalized_at** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

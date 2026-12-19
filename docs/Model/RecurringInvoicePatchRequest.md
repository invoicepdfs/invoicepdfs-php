# # RecurringInvoicePatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**frequency** | **string** | How often an invoice is issued: &#x60;daily&#x60;, &#x60;weekly&#x60;, &#x60;monthly&#x60;, &#x60;quarterly&#x60; or &#x60;yearly&#x60;. The occurrence already scheduled is not moved; the new rhythm counts from it. | [optional]
**interval** | **int** | Issue every N periods of the frequency: 2 with &#x60;monthly&#x60; is every other month. Counts from the occurrence already scheduled, which is not moved. | [optional]
**end_date** | **\DateTime** |  | [optional]
**max_occurrences** | **int** |  | [optional]
**numbering_sequence_id** | **string** |  | [optional]
**auto_finalize** | **bool** | true creates each generated invoice as &#x60;finalized&#x60; rather than &#x60;draft&#x60;. Nothing is emailed either way. | [optional]
**invoice_template** | [**\InvoicePDFs\Model\InvoiceDraftRequest**](InvoiceDraftRequest.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

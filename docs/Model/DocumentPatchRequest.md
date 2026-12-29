# # DocumentPatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**number** | **string** |  | [optional]
**document_type** | **string** |  | [optional]
**issue_date** | **\DateTime** |  | [optional]
**due_date** | **\DateTime** |  | [optional]
**currency** | **string** |  | [optional]
**locale** | **string** |  | [optional]
**business_profile_id** | **string** |  | [optional]
**customer_id** | **string** |  | [optional]
**source_document_id** | **string** |  | [optional]
**reason** | **string** |  | [optional]
**ship_to** | [**\InvoicePDFs\Model\PostalAddress**](PostalAddress.md) |  | [optional]
**buyer_reference** | **string** |  | [optional]
**tax_scheme** | **string** |  | [optional]
**delivery_date** | **\DateTime** |  | [optional]
**line_items** | [**\InvoicePDFs\Model\StandardLineItemInput[]**](StandardLineItemInput.md) |  | [optional]
**discounts** | [**\InvoicePDFs\Model\LineItemDiscountInput[]**](LineItemDiscountInput.md) |  | [optional]
**shipping** | [**\InvoicePDFs\Model\InvoiceShippingInput**](InvoiceShippingInput.md) |  | [optional]
**notes** | [**\InvoicePDFs\Model\InvoiceNoteInput[]**](InvoiceNoteInput.md) |  | [optional]
**terms** | [**\InvoicePDFs\Model\InvoiceTermInput[]**](InvoiceTermInput.md) |  | [optional]
**custom_fields** | [**\InvoicePDFs\Model\InvoiceCustomFieldInput[]**](InvoiceCustomFieldInput.md) |  | [optional]
**payment** | [**\InvoicePDFs\Model\InvoicePaymentInput**](InvoicePaymentInput.md) |  | [optional]
**branding** | [**\InvoicePDFs\Model\InvoiceBrandingInput**](InvoiceBrandingInput.md) |  | [optional]
**template_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

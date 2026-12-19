# # BatchItemInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**external_id** | **string** |  | [optional]
**document_type** | **string** |  | [optional] [default to 'invoice']
**data** | **array<string,mixed>** | The whole document inline, the same object &#x60;data&#x60; is when rendering one document: &#x60;invoice_number&#x60;, &#x60;issue_date&#x60;, &#x60;currency&#x60;, the &#x60;seller&#x60; and &#x60;buyer&#x60;, and &#x60;line_items&#x60;. Checked when the batch is submitted; an invalid item refuses the whole batch with 422. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

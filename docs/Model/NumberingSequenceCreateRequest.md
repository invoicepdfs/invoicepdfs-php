# # NumberingSequenceCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  |
**document_type** | **string** | The document type this sequence numbers. A document created without a &#x60;number&#x60; takes its number from the oldest sequence of its type. | [optional] [default to 'invoice']
**prefix** | **string** |  | [optional] [default to 'INV-']
**date_pattern** | **string** |  | [optional] [default to '{YYYY}-']
**padding** | **int** |  | [optional] [default to 5]
**next_number** | **int** |  | [optional] [default to 1]
**reset** | **string** |  | [optional] [default to 'yearly']

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

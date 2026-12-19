# # PaymentPatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **string** | The amount received, as a decimal string in major units such as &#x60;53.10&#x60;. Its currency is always the invoice&#39;s, so none is sent. | [optional]
**paid_at** | **\DateTime** | When the payment was received, as an ISO 8601 date-time. Send it in UTC: a UTC offset is dropped rather than converted. | [optional]
**method** | **string** |  | [optional]
**reference** | **string** |  | [optional]
**notes** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

# # WebhookEndpointCreatedOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  |
**url** | **string** |  |
**description** | **string** |  | [optional]
**events** | **string[]** |  |
**is_active** | **bool** |  |
**created_at** | **string** |  |
**updated_at** | **string** |  |
**secret** | **string** |  |
**secret_delivery** | **string** | Where the signing secret is: &#x60;response&#x60; — in &#x60;secret&#x60;, above; &#x60;dashboard&#x60; — withheld from a connector sign-in, and shown by rotating the secret on the dashboard&#39;s Webhooks page; &#x60;api_key&#x60; — withheld, and obtained by rotating it with an API key. | [optional] [default to 'response']
**secret_note** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

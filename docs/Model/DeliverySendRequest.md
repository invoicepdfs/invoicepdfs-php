# # DeliverySendRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**to** | **string[]** | Recipient email addresses. Not taken from the customer record, so pass the customer&#39;s email here. &#x60;to&#x60;, &#x60;cc&#x60; and &#x60;bcc&#x60; together hold at most 10 addresses. |
**cc** | **string[]** | Addresses to copy. | [optional]
**bcc** | **string[]** | Addresses to copy unseen. | [optional]
**subject** | **string** |  | [optional]
**message** | **string** |  | [optional]
**attach_pdf** | **bool** | Attach the document&#39;s final PDF: the newest render since it was finalized, or one made now. false sends the email without it. Files attached to the document go with the email either way. | [optional] [default to true]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

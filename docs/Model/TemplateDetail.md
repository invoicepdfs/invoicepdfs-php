# # TemplateDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template_id** | **string** |  |
**name** | **string** |  |
**description** | **string** | What the design looks like, in one line. |
**category** | **string** | &#x60;basic&#x60; is plain on white paper; &#x60;colorful&#x60; has tinted paper or filled areas. |
**colors** | **string[]** | The colours it shows, the main one first. |
**tags** | **string[]** | Its typeface and layout, such as &#x60;serif&#x60;, &#x60;striped rows&#x60; or &#x60;side column&#x60;. |
**preview_url** | **string** | A picture of a sample invoice in this design (WebP, 1000 pixels wide). Public. |
**thumbnail_url** | **string** | The same picture, 400 pixels wide. Public. |
**document_type** | **string** |  | [optional] [default to 'invoice']
**engine** | **string** |  | [optional] [default to 'html-css']
**config** | [**\InvoicePDFs\Model\TemplateConfig**](TemplateConfig.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

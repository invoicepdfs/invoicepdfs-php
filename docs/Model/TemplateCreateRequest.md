# # TemplateCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | A name for the template, shown when templates are listed; it is not printed on documents. |
**description** | **string** |  | [optional]
**base_template_id** | **string** | The built-in design this template adjusts: &#x60;tpl_modern&#x60; (the default), &#x60;tpl_classic&#x60;, &#x60;tpl_minimal&#x60;, &#x60;tpl_bold&#x60;, &#x60;tpl_compact&#x60; or &#x60;tpl_refined&#x60;. Any other id is refused, and it cannot be changed later. | [optional] [default to 'tpl_modern']
**config** | [**\InvoicePDFs\Model\TemplateConfig**](TemplateConfig.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

# # TemplateCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | A name for the template, shown when templates are listed; it is not printed on documents. |
**description** | **string** |  | [optional]
**base_template_id** | **string** | The built-in design this template adjusts, &#x60;tpl_graphite&#x60; by default. &#x60;GET /templates&#x60; lists them all. One that does not exist is saved as the default. It cannot be changed later. | [optional] [default to 'tpl_graphite']
**config** | [**\InvoicePDFs\Model\TemplateConfig**](TemplateConfig.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

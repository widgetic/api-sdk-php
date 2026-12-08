# # WorkflowCompositionOption

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  |
**name** | **string** |  |
**project_id** | **string** | The project the composition is in. A workflow chains only the compositions of its own project. |
**thumbnail_url** | **string** |  | [optional]
**published** | **bool** | Whether the composition can be shown at all (its widget has a published version). |
**allowed_websites** | **string[]** | The websites the composition may be embedded on; empty means anywhere. |
**inputs** | [**\WidgeticApi\Model\WorkflowCompositionOptionInputs**](WorkflowCompositionOptionInputs.md) |  |
**actions** | [**\WidgeticApi\Model\WorkflowCompositionOptionActions**](WorkflowCompositionOptionActions.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

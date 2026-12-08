# # CreateWorkspaceWorkflowRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  |
**composition_id** | **string** | A composition of this workspace to start with. Its project is the workflow&#39;s project. | [optional]
**project_id** | **string** | The project the workflow is made in. Needed when no &#x60;compositionId&#x60; says which; when both are sent they must be the same project. | [optional]
**timezone** | **string** | An IANA time zone name; UTC when not given. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

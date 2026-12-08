# # StopWorkspaceABTestRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**revision** | **int** | The revision the caller last read. When it is no longer current the request is refused with 409 and &#x60;details.reason&#x60; &#x60;revision_changed&#x60;. Omit it to keep last-write-wins behaviour. | [optional]
**winning_variant_id** | **string** | ID of the winning variant (optional). Leave it out to stop the test with no winner. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

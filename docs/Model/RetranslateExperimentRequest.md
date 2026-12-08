# # RetranslateExperimentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**languages** | **string[]** | Specific languages to retranslate (optional) | [optional]
**revision** | **int** | The revision the caller last read. When it is no longer current the request is refused with 409 and &#x60;details.reason&#x60; &#x60;revision_changed&#x60;. Omit it to keep last-write-wins behaviour. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

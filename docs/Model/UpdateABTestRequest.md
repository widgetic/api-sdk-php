# # UpdateABTestRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**revision** | **int** | The revision the caller last read. When it is no longer current the request is refused with 409 and &#x60;details.reason&#x60; &#x60;revision_changed&#x60;. Omit it to keep last-write-wins behaviour. | [optional]
**name** | **string** |  | [optional]
**description** | **string** |  | [optional]
**status** | **string** | The state to move the test to. A draft can only start (running). A running test can be paused, completed or graduated, and a paused test can resume (running), be completed or be graduated. A completed or graduated test has ended and stays ended. Naming the state the test is already in changes nothing. A test graduates to one of its versions, so to graduate a test stop it and name the winning version instead. | [optional]
**success_metrics** | **string[]** | Metrics to track. Can only be changed while the test is a draft; must include the primary metric. | [optional]
**primary_metric** | **string** | The goal the test measures. Can only be changed while the test is a draft. | [optional]
**variants** | [**\WidgeticApi\Model\UpdateABTestRequestVariantsInner[]**](UpdateABTestRequestVariantsInner.md) | The goal element of each version, matched to an existing version by &#x60;id&#x60;. Can only be changed while the test is a draft: once a test has started its goal and elements are fixed, so the counts stay comparable. | [optional]
**confidence_level** | **float** |  | [optional]
**min_sample_size** | **int** |  | [optional]
**auto_graduate** | **bool** |  | [optional]
**graduation_threshold** | **float** |  | [optional]
**start_date** | **\DateTime** |  | [optional]
**end_date** | **\DateTime** |  | [optional]
**duration_days** | **int** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

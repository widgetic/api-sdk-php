# # CreateABTestRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Display name for the A/B test |
**description** | **string** | Optional description of what the test is measuring | [optional]
**project_id** | **string** | The project to file the test in. Left out, the test goes in the project of the compositions its versions show, which must all be in one project (a version from another project is refused with 400 and &#x60;PROJECT_MISMATCH&#x60;). The caller must be able to edit that project: 403 &#x60;PROJECT_READ_ONLY&#x60; when they can only look, 404 &#x60;PROJECT_NOT_FOUND&#x60; when they are not part of it or it is in another workspace. | [optional]
**workspace_type** | **string** | Workspace type, always organization; it may be left out (the workspace is the one in the path) | [optional]
**variants** | [**\WidgeticApi\Model\CreateABTestRequestVariantsInner[]**](CreateABTestRequestVariantsInner.md) | The versions compared, two to four. Each version shows its own composition. |
**success_metrics** | **string[]** | Metrics to track. Must include the primary metric. | [optional]
**primary_metric** | **string** | The one goal the test measures and the winner is decided on: the only conversion that counts. One of the goals &#x60;GET /metrics/available&#x60; lists as available. |
**confidence_level** | **float** |  | [optional] [default to 0.95]
**min_sample_size** | **int** |  | [optional] [default to 1000]
**auto_graduate** | **bool** |  | [optional] [default to true]
**graduation_threshold** | **float** |  | [optional] [default to 0.95]
**start_date** | **\DateTime** |  | [optional]
**end_date** | **\DateTime** |  | [optional]
**duration_days** | **int** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

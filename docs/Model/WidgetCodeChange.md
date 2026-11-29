# # WidgetCodeChange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**path** | **string** | The path in the repository, for example &#x60;src/routes/+page.svelte&#x60;. |
**status** | **string** | &#x60;added&#x60; for a file that did not exist before the build, &#x60;modified&#x60; for one that did. |
**additions** | **int** | Lines put in, counted over the whole file even when &#x60;patch&#x60; was cut. |
**deletions** | **int** | Lines taken out, counted over the whole file even when &#x60;patch&#x60; was cut. |
**patch** | **string** | The change as unified hunks, with three unchanged lines of context around every change. Empty when it did not fit (then &#x60;truncated&#x60; is true). |
**truncated** | **bool** | Present and true when &#x60;patch&#x60; was cut short or left out (a size bound, or a line so long it was cut). The counts stay the true ones. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

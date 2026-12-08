# # ErrorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** | Always &#x60;false&#x60; on a failure. |
**message** | **string** | The same text as &#x60;error.message&#x60;, for a caller that reads one line. Written for a person and possibly translated: match on &#x60;error.code&#x60;, not on this text. |
**error** | [**\WidgeticApi\Model\ErrorDetail**](ErrorDetail.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

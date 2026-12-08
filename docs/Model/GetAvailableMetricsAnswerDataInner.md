# # GetAvailableMetricsAnswerDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Metric identifier | [optional]
**name** | **string** | Human-readable metric name | [optional]
**description** | **string** | What counts as one conversion of this goal | [optional]
**tracking** | **string** | automatic: recognised by the embed SDK from what visitors do. widget-event: counted only when the widget reports it. | [optional]
**supports_element_target** | **bool** | Whether a version can name the element of its widget that counts (goal_target) | [optional]
**available** | **bool** | Whether a test can be created with this goal | [optional]
**unavailable_reason** | **string** | Why the goal cannot be chosen; present when available is false | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

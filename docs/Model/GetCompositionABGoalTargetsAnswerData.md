# # GetCompositionABGoalTargetsAnswerData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**composition_id** | **string** |  | [optional]
**complete** | **bool** | Always false for now; elements built while the widget runs are not listed | [optional]
**note** | **string** | Why the list is empty or limited | [optional]
**goals** | [**\WidgeticApi\Model\GetCompositionABGoalTargetsAnswerDataGoalsInner[]**](GetCompositionABGoalTargetsAnswerDataGoalsInner.md) | The goals this widget can be measured on, decided when its published version was generated (from its source, so it covers elements the widget builds while it runs). Only goals the platform counts by itself are declared. &#x60;null&#x60; means the version declared nothing (a widget generated before goals were declared, or one with nothing to press, submit or play): offer the goals from &#x60;GET /metrics/available&#x60; as before. Not narrowed by &#x60;metric&#x60;. | [optional]
**targets** | [**\WidgeticApi\Model\GetCompositionABGoalTargetsAnswerDataTargetsInner[]**](GetCompositionABGoalTargetsAnswerDataTargetsInner.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

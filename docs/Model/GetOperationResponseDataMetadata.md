# # GetOperationResponseDataMetadata

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**plan** | [**\WidgeticApi\Model\WidgetPlan**](WidgetPlan.md) | The plan of a code generation, published when it is made and again each time a step changes (&#x60;pending&#x60;, &#x60;in_progress&#x60;, &#x60;done&#x60;, &#x60;failed&#x60;). &#x60;null&#x60; when the build was called off, so the client hides the plan it showed. | [optional]
**outcome** | **string** | &#x60;needs_answers&#x60; on a code generation that completed by asking questions: nothing was built, the credit was returned, and the card is in &#x60;clarification&#x60;. Absent on every other outcome. | [optional]
**clarification** | [**\WidgeticApi\Model\WidgetClarification**](WidgetClarification.md) | The card of questions, present with &#x60;outcome&#x60; &#x60;needs_answers&#x60;. | [optional]
**next_steps** | [**\WidgeticApi\Model\WidgetNextStep[]**](WidgetNextStep.md) | Suggested next improvements of a completed code generation, the recommended one first. Absent when none were made in time or the build was not kept. | [optional]
**code_changes** | [**\WidgeticApi\Model\WidgetCodeChanges**](WidgetCodeChanges.md) | What a completed code generation changed in the widget&#39;s files, per file as unified hunks, for a client that declared &#x60;clientCapabilities.codeChanges&#x60;. Absent when the build was not kept, when it was the first message of a conversation (it replaces what the repository held, so there is nothing to compare), or when nothing a person could see changed. | [optional]
**started_by** | **string** | &#x60;agent&#x60; on a code generation that an agent began (the Widgetic assistant, or an MCP client through &#x60;create_widget&#x60;, &#x60;replicate_widget&#x60; or &#x60;revise_widget&#x60;): nobody pressed a button for it, so an editor that shows the widget can say who is building and offer to take over. Absent on a generation the person began in the editor. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

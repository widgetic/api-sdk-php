# # CreateABTestRequestVariantsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Name of the variant (e.g., &#39;Control&#39;, &#39;Variant A&#39;) |
**description** | **string** | Optional description for the variant | [optional]
**composition_id** | **string** | The composition to use for this variant |
**traffic_percentage** | **float** | Percentage of traffic for this variant. The shares of all versions add up to 100. |
**goal_target** | **string** | The element inside this version&#39;s widget that counts as the goal, as a CSS selector for one element (for example &#x60;[data-widgetic-goal&#x3D;\&quot;cta\&quot;]&#x60; or &#x60;#subscribe&#x60;). Leave it out to count the goal anywhere in the widget. Only goals that support an element (see &#x60;GET /metrics/available&#x60;) take one. Use &#x60;GET /workspaces/{workspaceId}/compositions/{id}/ab-goal-targets&#x60; to list the candidates. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

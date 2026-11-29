# # WorkflowStats

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workflow_id** | **string** |  |
**version_id** | **string** | The version counted, or null when all versions are. | [optional]
**from** | **string** | First UTC day counted (YYYY-MM-DD). |
**to** | **string** | Last UTC day counted (YYYY-MM-DD). |
**started** | **int** | Visitors who started the workflow in the range; null when all versions are counted. | [optional]
**nodes** | [**\WidgeticApi\Model\WorkflowCounter[]**](WorkflowCounter.md) | Visitors who reached each block. |
**edges** | [**\WidgeticApi\Model\WorkflowCounter[]**](WorkflowCounter.md) | Visitors who took each connection. |
**failed** | [**\WidgeticApi\Model\WorkflowCounter[]**](WorkflowCounter.md) | Times moving on to a block failed and the visitor stayed, whatever the reason: every failure is counted here, including the ones whose browser did not say why. A try is counted, not a visitor: a step is tried once more after 30 seconds, so one visitor can count twice. |
**failed_reasons** | [**\WidgeticApi\Model\WorkflowFailureReasonCounter[]**](WorkflowFailureReasonCounter.md) | Why those failed, where the visitor&#39;s browser said why: one entry for each block and reason that has a count. The reasons of a block add up to at most its &#x60;failed&#x60; total, never more: a failure reported by an embed that does not say why (an older one) is in &#x60;failed&#x60; and in none of these, so a block whose reasons add up to less has some of unknown reason. Empty when no failure in the range had a reason. Sent by gateways that keep reasons; a client that reads a gateway without them treats a missing list as empty. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

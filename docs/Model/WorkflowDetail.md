# # WorkflowDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  |
**name** | **string** |  |
**project_id** | **string** | The project the workflow is in. Who may open, change or delete the workflow is that project&#39;s access, and every composition it chains is in the same project. It is set when the workflow is made and never changes. |
**managed_user_id** | **string** | The customer of a partner (a managed user) this workflow was made for, or null when it is its workspace&#39;s own. A customer&#39;s editor session lists and opens only the workflows filed under that customer; the partner&#39;s own account sees every customer&#39;s and tells them apart by this. It is set when the workflow is made and never changes. | [optional]
**managed_user_external_id** | **string** | Your own id for that customer (the &#x60;externalId&#x60; you registered it with), so a workflow can be matched to your own records without a second call. Only in the list of a partner&#39;s own workspace (&#x60;listWorkflows&#x60;); null for a workflow that is the workspace&#39;s own, and not part of the answer for one workflow. | [optional]
**status** | [**\WidgeticApi\Model\WorkflowStatus**](WorkflowStatus.md) |  |
**revision** | **int** | Rises by one with every save. A save, a publish, a discard and a restore each name the revision they started from. |
**unpublished_changes** | **bool** | Whether the draft differs from the live version. |
**composition_ids** | **string[]** |  |
**block_count** | **int** |  |
**timezone** | **string** | The zone date and time triggers are read in (stored as UTC). |
**runs_count** | **int** | Visitors who started the workflow, over its whole life. |
**live_version_id** | **string** |  | [optional]
**created_at** | **\DateTime** |  |
**updated_at** | **\DateTime** |  |
**first_published_at** | **\DateTime** |  | [optional]
**last_published_at** | **\DateTime** |  | [optional]
**paused_at** | **\DateTime** |  | [optional]
**archived_at** | **\DateTime** |  | [optional]
**graph** | [**\WidgeticApi\Model\WorkflowGraph**](WorkflowGraph.md) |  |
**live_version** | [**\WidgeticApi\Model\WorkflowVersion**](WorkflowVersion.md) | The version visitors get, without its graph; null before the first publish. | [optional]
**ever_published** | **bool** | Whether it was ever published (it then has versions and counts, and visitors may have run it). |
**last_edited_by** | [**\WidgeticApi\Model\WorkflowDetailAllOfLastEditedBy**](WorkflowDetailAllOfLastEditedBy.md) |  | [optional]
**last_edited_at** | **\DateTime** | When that latest change was made. Present whenever &#x60;lastEditedBy&#x60; is. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

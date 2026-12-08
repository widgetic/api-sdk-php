# # ABTest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Unique identifier for the A/B test | [optional]
**creator_id** | **string** | ID of the user who created this test | [optional]
**organization_id** | **string** | ID of the workspace (organization) the test belongs to | [optional]
**project_id** | **string** | The project the test is filed in. Everyone who can open that project can open the test, and every version shows a composition of that project. It is set when the test is created and an edit never changes it; the test moves with its project when the project is moved to another workspace. | [optional]
**workspace_type** | **string** | Workspace type, always organization (there is no personal workspace any more) | [optional]
**managed_user_id** | **string** | The customer of a partner (a managed user) this test was made for. It is set when the test is created with the partner&#39;s key and the customer&#39;s header (&#x60;X-Managed-User-Id&#x60; or &#x60;X-Managed-User-External-Id&#x60;), and never changes; null for a test made without one. In the list of a partner&#39;s own workspace, a test with no tag of its own shows the customer who made the composition of its first version, when there is one. It is not a field to send: the customer comes from the header. | [optional]
**managed_user_external_id** | **string** | Your own id for that customer (the &#x60;externalId&#x60; you registered it with). Only in the list of a partner&#39;s own workspace. | [optional]
**name** | **string** | Display name for the A/B test | [optional]
**description** | **string** | Optional description of what the test is measuring | [optional]
**status** | **string** | Current status of the test | [optional]
**revision** | **int** | Optimistic concurrency revision; bumped on each person-driven change to the test. | [optional] [readonly]
**success_metrics** | **string[]** | Array of success metrics being tracked | [optional]
**primary_metric** | **string** | Primary metric used for statistical significance | [optional]
**confidence_level** | **float** | Required confidence level (e.g., 0.95 for 95%) | [optional]
**min_sample_size** | **int** | Minimum sample size required before results are considered valid | [optional]
**auto_graduate** | **bool** | Whether the test should automatically graduate when significance is reached | [optional]
**graduation_threshold** | **float** | Threshold for automatic graduation | [optional]
**start_date** | **\DateTime** | When the test started or will start | [optional]
**end_date** | **\DateTime** | When the test ended or will end | [optional]
**duration_days** | **int** | Duration of the test in days | [optional]
**winning_variant_id** | **string** | ID of the winning variant (if test has concluded) | [optional]
**graduated_at** | **\DateTime** | When the test was graduated | [optional]
**statistical_significance** | **float** | Statistical significance level achieved | [optional]
**created_at** | **\DateTime** | When the test was created | [optional]
**updated_at** | **\DateTime** | When the test was last updated | [optional]
**variants** | [**\WidgeticApi\Model\ABTestVariant[]**](ABTestVariant.md) | Associated test variants | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

# # Translation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Unique identifier for the translation experiment | [optional]
**creator_id** | **string** | ID of the user who created this translation | [optional]
**name** | **string** | Display name for the translation experiment | [optional]
**description** | **string** | Optional description of the translation experiment | [optional]
**root_composition_id** | **string** | ID of the original composition being translated | [optional]
**project_id** | **string** | The project the translation is filed in: the project of its original composition, and of every language copy. Everyone who can open that project can open the translation. It is set when the translation is created and an edit never changes it; the translation moves with its project when the project is moved to another workspace. | [optional]
**managed_user_id** | **string** | The customer of a partner (a managed user) this translation was made for. It is set when the translation is created with the partner&#39;s key and the customer&#39;s header (&#x60;X-Managed-User-Id&#x60; or &#x60;X-Managed-User-External-Id&#x60;), and never changes; null for a translation made without one. In the list of a partner&#39;s own workspace, a translation with no tag of its own shows the customer who made its original composition, when there is one. It is not a field to send: the customer comes from the header. | [optional]
**managed_user_external_id** | **string** | Your own id for that customer (the &#x60;externalId&#x60; you registered it with). Only in the list of a partner&#39;s own workspace. | [optional]
**root_language** | **string** | Original language code of the composition | [optional]
**status** | **string** | Current status of the translation experiment | [optional]
**revision** | **int** | Optimistic concurrency revision; bumped on each person-driven change. | [optional] [readonly]
**embed_code** | **string** | Generated embed code for the translation experiment | [optional]
**selected_languages** | **string[]** | Array of language codes included in this experiment | [optional]
**total_views** | **int** | Total number of views across all language variants | [optional]
**created_at** | **\DateTime** | When the translation was created | [optional]
**updated_at** | **\DateTime** | When the translation was last updated | [optional]
**origin** | **string** | Whether this translation was created manually or by workspace automation | [optional]
**sync_status** | **string** | Reconciliation state when the root composition changes | [optional]
**last_synced_at** | **\DateTime** | When language versions were last rebuilt from the root | [optional]
**variants** | [**\WidgeticApi\Model\TranslationVariant[]**](TranslationVariant.md) | Associated translation variants for each language | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

# # Composition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Unique identifier for the composition |
**widget_id** | **string** | ID of the widget this composition is based on |
**name** | **string** | Name of the composition |
**content** | **object** | Content data for the composition |
**content_version** | **int** | Monotonic content version when the content_version migration is applied | [optional]
**status** | **string** | Current status of the composition |
**created_at** | **\DateTime** | When the composition was created |
**updated_at** | **\DateTime** | When the composition was last updated |
**embed_settings** | **object** | Settings for embedding the composition | [optional]
**design** | **object** | Design settings for the composition | [optional]
**project_id** | **string** | ID of the project this composition belongs to | [optional]
**managed_user_id** | **string** | The managed user the composition was made for, or null when it is your own. List one managed user&#39;s compositions with the &#x60;managedUserId&#x60; or &#x60;managedUserExternalId&#x60; query parameter of &#x60;getAllCompositions&#x60;. | [optional]
**managed_user_external_id** | **string** | Your own id for that managed user (the &#x60;externalId&#x60; you registered it with). Only in the contents of a project of a partner&#39;s own workspace (&#x60;getProjectContents&#x60;); null for what is the account&#39;s own. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

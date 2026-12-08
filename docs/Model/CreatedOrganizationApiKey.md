# # CreatedOrganizationApiKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **string** | The secret. Send it as a bearer token, in the &#x60;Authorization&#x60; header. Shown once. It starts with &#x60;wdg_org_&#x60;, or with &#x60;wgt_prt_&#x60; when the workspace is a partner&#39;s home |
**key_id** | **string** | The id of the key |
**key_preview** | **string** |  |
**name** | **string** |  |
**is_active** | **bool** |  |
**created_at** | **\DateTime** |  |
**updated_at** | **\DateTime** |  | [optional]
**expires_at** | **\DateTime** |  | [optional]
**last_used_at** | **\DateTime** |  | [optional]
**scopes** | [**\WidgeticApi\Model\ApiKeyScope[]**](ApiKeyScope.md) | What the key may do. A key made without scopes holds every scope |
**preset** | **string** | The name the scopes amount to |
**project_ids** | **string[]** | The projects the key was made for. Null is a key for every project of the workspace |
**origin** | **string** | What made the key. &#x60;cli&#x60; is the token the Widgetic CLI is given when a person signs in from a browser (&#x60;widgetic auth login&#x60;); null is a key made by hand | [optional]
**client_description** | **string** | What the program said of itself when it asked for the key (for a &#x60;cli&#x60; key, the computer it runs on). Text for a person to read; null for a key made by hand | [optional]
**renews_while_used** | **bool** | True when &#x60;expiresAt&#x60; moves forward every time the key is used: the token the CLI is given ends 30 days after it was last used, so the date is a deadline only for a key that is left alone. False for a key made by hand | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

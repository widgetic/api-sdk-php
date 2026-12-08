# # OrganizationApiKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key_id** | **string** | The id of the key. Use it to rename, switch off, delete or read the usage of the key |
**key_preview** | **string** | The first characters of the key, to tell keys apart. Not enough to use it |
**name** | **string** | The name given to the key |
**is_active** | **bool** | Whether the key works. A key that is switched off is refused until it is switched on again |
**created_at** | **\DateTime** |  |
**updated_at** | **\DateTime** |  | [optional]
**expires_at** | **\DateTime** | When the key stops working. Null when it does not expire | [optional]
**last_used_at** | **\DateTime** | When the key was last used. Null when it never was | [optional]
**scopes** | [**\WidgeticApi\Model\ApiKeyScope[]**](ApiKeyScope.md) | What the key may do. A key with full access holds every scope. The scopes of a key are fixed when it is made |
**preset** | **string** | The name the scopes amount to. &#x60;full_access&#x60; is a key that is not limited, &#x60;read_only&#x60; and &#x60;content&#x60; are the ready-made lists, and &#x60;custom&#x60; is any other list |
**project_ids** | **string[]** | The projects the key may use. Null is a key for every project of the workspace (every key made before projects could be chosen). A list is a key for those projects only: what a call with the key may reach is the projects of the person it acts for, narrowed to this list. The list is fixed when the key is made |
**origin** | **string** | What made the key. &#x60;cli&#x60; is the token the Widgetic CLI is given when a person signs in from a browser (&#x60;widgetic auth login&#x60;); null is a key made by hand | [optional]
**client_description** | **string** | What the program said of itself when it asked for the key (for a &#x60;cli&#x60; key, the computer it runs on). Text for a person to read; null for a key made by hand | [optional]
**renews_while_used** | **bool** | True when &#x60;expiresAt&#x60; moves forward every time the key is used: the token the CLI is given ends 30 days after it was last used, so the date is a deadline only for a key that is left alone. False for a key made by hand | [optional]
**allowed_ip_ranges** | **string[]** | IPv4 or IPv6 addresses or CIDR ranges that may use this key. Empty means every address. Not a secret. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

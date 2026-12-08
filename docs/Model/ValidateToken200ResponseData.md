# # ValidateToken200ResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**valid** | **bool** |  | [optional]
**token_type** | **string** |  | [optional]
**scopes** | **string[]** |  | [optional]
**user_id** | **string** |  | [optional]
**expires_at** | **\DateTime** | When the credential stops working. An API key made with an expiry reports it; a key that was made with none reports null, as does a signed-in session. A key that renews while it is used (the token the CLI is given when a person signs in from a browser, &#x60;renewsWhileUsed&#x60;) reports the expiry it has now, and every day it is used moves it forward, so it is reached only by a key that is left alone. | [optional]
**renews_while_used** | **bool** | True for a key whose expiry moves forward every time it is used (the CLI&#39;s token: it ends 30 days after it was last used), so a program that shows &#x60;expiresAt&#x60; can say that the date is not a deadline for a key that is in use. False for every other credential. | [optional]
**workspace** | [**\WidgeticApi\Model\ValidateToken200ResponseDataWorkspace**](ValidateToken200ResponseDataWorkspace.md) |  | [optional]
**projects** | [**\WidgeticApi\Model\ValidateToken200ResponseDataProjectsInner[]**](ValidateToken200ResponseDataProjectsInner.md) | The projects the credential is limited to, in the order they were chosen. Null for a credential that is not limited to projects: it reaches every project its person may use. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

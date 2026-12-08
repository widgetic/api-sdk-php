# WidgeticApi\OrganizationsApi

All URIs are relative to https://api.widgetic.com/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**addOrganizationDomain()**](OrganizationsApi.md#addOrganizationDomain) | **POST** /organizations/{orgId}/domains | Add Organization Allowed Domain |
| [**createOrganizationApiKey()**](OrganizationsApi.md#createOrganizationApiKey) | **POST** /organizations/{orgId}/api-keys | Create Organization API Key |
| [**createOrganizationTranslation()**](OrganizationsApi.md#createOrganizationTranslation) | **POST** /organizations/{orgId}/translations | Create Organization Translation |
| [**deleteOrganizationApiKey()**](OrganizationsApi.md#deleteOrganizationApiKey) | **DELETE** /organizations/{orgId}/api-keys/{keyId} | Delete Organization API Key |
| [**deleteOrganizationDomain()**](OrganizationsApi.md#deleteOrganizationDomain) | **DELETE** /organizations/{orgId}/domains/{domainId} | Delete Organization Allowed Domain |
| [**getOrganizationApiKeyUsageLogs()**](OrganizationsApi.md#getOrganizationApiKeyUsageLogs) | **GET** /organizations/{orgId}/api-keys/{keyId}/logs | Get Organization API Key Usage Logs |
| [**getOrganizationApiKeys()**](OrganizationsApi.md#getOrganizationApiKeys) | **GET** /organizations/{orgId}/api-keys | Get Organization API Keys |
| [**getOrganizationDomains()**](OrganizationsApi.md#getOrganizationDomains) | **GET** /organizations/{orgId}/domains | Get Organization Allowed Domains |
| [**listOrganizationTranslations()**](OrganizationsApi.md#listOrganizationTranslations) | **GET** /organizations/{orgId}/translations | List Organization Translations |
| [**updateOrganizationApiKey()**](OrganizationsApi.md#updateOrganizationApiKey) | **PUT** /organizations/{orgId}/api-keys/{keyId} | Update Organization API Key |
| [**updateOrganizationDomain()**](OrganizationsApi.md#updateOrganizationDomain) | **PUT** /organizations/{orgId}/domains/{domainId} | Update Organization Allowed Domain |


## `addOrganizationDomain()`

```php
addOrganizationDomain($org_id, $add_domain_request): \WidgeticApi\Model\AddOrganizationDomainResponse
```

Add Organization Allowed Domain

Adds a new domain to the workspace's allowed domains list for widget embedding restrictions. The list of an ordinary workspace holds at most 50 websites (a 409 says so); the home workspace of a partner has no limit, because a partner adds its customers' websites by code.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\OrganizationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$org_id = 'org_id_example'; // string | Organization ID
$add_domain_request = new \WidgeticApi\Model\AddDomainRequest(); // \WidgeticApi\Model\AddDomainRequest

try {
    $result = $apiInstance->addOrganizationDomain($org_id, $add_domain_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationsApi->addOrganizationDomain: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **org_id** | **string**| Organization ID | |
| **add_domain_request** | [**\WidgeticApi\Model\AddDomainRequest**](../Model/AddDomainRequest.md)|  | |

### Return type

[**\WidgeticApi\Model\AddOrganizationDomainResponse**](../Model/AddOrganizationDomainResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createOrganizationApiKey()`

```php
createOrganizationApiKey($org_id, $idempotency_key, $create_organization_api_key_request): \WidgeticApi\Model\CreatedOrganizationApiKeyResponse
```

Create Organization API Key

Create a new API key for a specific organization (workspace) and return its secret in `key`. That is the only time the secret is shown: Widgetic keeps a hash, so a key that was not stored cannot be recovered, only replaced. Only accessible by organization owners and admins with MANAGE_API_KEYS permission.  Only a person signed in on widgetic.com can make a key: a request made with an API key or an SDK token is refused with 403, so a leaked key cannot be used to make a second one that survives its revocation.  An `Idempotency-Key` header is required (8 to 50 characters: letters, digits, `-` and `_`). A retry with the same header and the same body returns the same answer instead of making a second key, and the same header with a different body is refused with 422.  The key acts as the workspace and works in that workspace only. A workspace on its free trial or without a plan cannot make one (a workspace on a paid plan can have keys, with no limit on how many; a partner's home needs no plan).  **The workspace decides which kind of key it is given, and the request has no field for it.** The key of a partner's home workspace is the partner's key and starts with `wgt_prt_`: it acts with the partner role, so it opens the partner routes (managed users, presets, editor sessions, `GET /partners/mine`) and is held to the partner's standing (a partner that is paused or behind on a payment may pay and read, and nothing else). The `partner:read` and `partner:write` scopes are for those keys; in any other workspace the partner routes refuse the key whatever its scopes say. Every other workspace's key starts with `wdg_org_`. A partner has one workspace and one kind of key: a partner's account makes no key of its own, and Widgetic never makes or sends a key for a partner. The owner makes each one here, one per integration, with the scopes that integration needs.  A key can be limited to what it needs. Send a `preset` (`read_only`, `content` or `full_access`) or a list of `scopes`, never both. Send neither for a key that can do everything the workspace's owner can, as every key made before scopes existed. A limited key is refused with 403 and the code `API_KEY_SCOPE_MISSING` on anything outside its scopes, so a key held by a build server or by a script can be given only the part of the API it uses. The scopes of a key are fixed when it is made: to widen one, make a new key and delete the old one. A limited key cannot make, change or delete keys, open the MCP endpoint, exchange tokens or reach the administration routes. The list of scopes is in the `ApiKeyScope` schema.  A key can also be made for some projects. Send `projectIds`, a list of projects of this workspace, for a key that works in those projects only; leave it out for a key for every project, as every key made before projects could be chosen. What a call with the key may reach is the projects of the person it acts for, narrowed to the list: a key never opens a project its owner cannot. A key for some projects is refused with 403 and the code `API_KEY_PROJECT_SCOPE` on a request about the whole workspace (members, billing, domains, keys) and on a request that names a project outside its list; creating a widget, a composition or a file with it needs a project inside the list. The projects of a key are fixed when it is made, like its scopes: to widen one, make a new key and delete the old one. A customer project of a partner cannot be named. `GET /tokens/validate` says which projects a key covers.  The dashboard asks the owner for the account's password again before it makes a key (an account that signs in with Google or GitHub has none to give), because a key outlives the session that made it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\OrganizationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$org_id = 'org_id_example'; // string | Organization ID
$idempotency_key = 9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d; // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
$create_organization_api_key_request = new \WidgeticApi\Model\CreateOrganizationApiKeyRequest(); // \WidgeticApi\Model\CreateOrganizationApiKeyRequest

try {
    $result = $apiInstance->createOrganizationApiKey($org_id, $idempotency_key, $create_organization_api_key_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationsApi->createOrganizationApiKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **org_id** | **string**| Organization ID | |
| **idempotency_key** | **string**| Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | |
| **create_organization_api_key_request** | [**\WidgeticApi\Model\CreateOrganizationApiKeyRequest**](../Model/CreateOrganizationApiKeyRequest.md)|  | |

### Return type

[**\WidgeticApi\Model\CreatedOrganizationApiKeyResponse**](../Model/CreatedOrganizationApiKeyResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createOrganizationTranslation()`

```php
createOrganizationTranslation($org_id, $create_workspace_translation_request, $x_managed_user_id, $x_managed_user_external_id): \WidgeticApi\Model\TranslationWithMessageResponse
```

Create Organization Translation

Create a new translation experiment in the organization.  The translation is filed in one project, and everyone who can open that project can open the translation. Name the project with `projectId`, or leave it out and the translation goes in the project of the composition it translates (a composition is in one project); a `projectId` that is not that project is refused with 400 and `PROJECT_MISMATCH`. You must be able to edit the project (403 and `PROJECT_READ_ONLY` when you can only look at it). A key or a connection given selected projects can create a translation in those projects only (403 and `PROJECT_OUT_OF_SCOPE`). The copy made for each language is in the same project.  Called for one managed user (`X-Managed-User-Id` or `X-Managed-User-External-Id`), the translation is filed under that customer (`managedUserId` in the answer), the original composition has to be one of that customer's, and the composition made for each language is filed under the customer too: an original composition of another customer, or one of your own account, answers 404 as if it did not exist. A customer may hold only so many translations (`details.limit` says how many), and a customer that is switched off cannot be given a new one. The customer comes from the header and nowhere else: a `managedUserId` in the body is not read.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\OrganizationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$org_id = 'org_id_example'; // string | Organization ID
$create_workspace_translation_request = new \WidgeticApi\Model\CreateWorkspaceTranslationRequest(); // \WidgeticApi\Model\CreateWorkspaceTranslationRequest
$x_managed_user_id = 3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90; // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.
$x_managed_user_external_id = customer-1042; // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.

try {
    $result = $apiInstance->createOrganizationTranslation($org_id, $create_workspace_translation_request, $x_managed_user_id, $x_managed_user_external_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationsApi->createOrganizationTranslation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **org_id** | **string**| Organization ID | |
| **create_workspace_translation_request** | [**\WidgeticApi\Model\CreateWorkspaceTranslationRequest**](../Model/CreateWorkspaceTranslationRequest.md)|  | |
| **x_managed_user_id** | **string**| The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |
| **x_managed_user_external_id** | **string**| Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |

### Return type

[**\WidgeticApi\Model\TranslationWithMessageResponse**](../Model/TranslationWithMessageResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteOrganizationApiKey()`

```php
deleteOrganizationApiKey($org_id, $key_id): \WidgeticApi\Model\DeleteOrganizationApiKeyResponse
```

Delete Organization API Key

Delete an organization API key permanently. The key stops working at once on the server that took the request and within a minute on the others, and cannot be brought back: make a new one instead. To stop a key without losing it, switch it off with `updateOrganizationApiKey`. Only accessible by organization owners and admins with MANAGE_API_KEYS permission.  The dashboard asks the owner for the account's password again before it deletes a key, because deleting the keys stops every integration that uses them. An API key can still delete a key without a password: deleting only narrows what works, so a partner whose integration finds a leaked key in its logs can cut it off.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\OrganizationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$org_id = 'org_id_example'; // string | Organization ID
$key_id = 'key_id_example'; // string | API key ID

try {
    $result = $apiInstance->deleteOrganizationApiKey($org_id, $key_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationsApi->deleteOrganizationApiKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **org_id** | **string**| Organization ID | |
| **key_id** | **string**| API key ID | |

### Return type

[**\WidgeticApi\Model\DeleteOrganizationApiKeyResponse**](../Model/DeleteOrganizationApiKeyResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteOrganizationDomain()`

```php
deleteOrganizationDomain($org_id, $domain_id): \WidgeticApi\Model\DeleteOrganizationDomainResponse
```

Delete Organization Allowed Domain

Removes a domain from the organization's allowed domains list

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\OrganizationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$org_id = 'org_id_example'; // string | Organization ID
$domain_id = 'domain_id_example'; // string | Domain ID

try {
    $result = $apiInstance->deleteOrganizationDomain($org_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationsApi->deleteOrganizationDomain: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **org_id** | **string**| Organization ID | |
| **domain_id** | **string**| Domain ID | |

### Return type

[**\WidgeticApi\Model\DeleteOrganizationDomainResponse**](../Model/DeleteOrganizationDomainResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getOrganizationApiKeyUsageLogs()`

```php
getOrganizationApiKeyUsageLogs($org_id, $key_id, $limit): \WidgeticApi\Model\GetOrganizationApiKeyUsageLogsResponse
```

Get Organization API Key Usage Logs

Retrieves usage logs for a specific organization API key with detailed information about each API call. Use it to see whether a key is still in use before deleting it, or to see what a key that should not be in use has been doing

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\OrganizationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$org_id = 'org_id_example'; // string | Organization ID
$key_id = 'key_id_example'; // string | ID of the API key to get logs for
$limit = 500; // int | Maximum number of log entries to return

try {
    $result = $apiInstance->getOrganizationApiKeyUsageLogs($org_id, $key_id, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationsApi->getOrganizationApiKeyUsageLogs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **org_id** | **string**| Organization ID | |
| **key_id** | **string**| ID of the API key to get logs for | |
| **limit** | **int**| Maximum number of log entries to return | [optional] [default to 500] |

### Return type

[**\WidgeticApi\Model\GetOrganizationApiKeyUsageLogsResponse**](../Model/GetOrganizationApiKeyUsageLogsResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getOrganizationApiKeys()`

```php
getOrganizationApiKeys($org_id): \WidgeticApi\Model\GetOrganizationApiKeys200Response
```

Get Organization API Keys

Retrieve all API keys for a specific organization (workspace): name, the first characters of the key, when it was made, when it expires, when it was last used, whether it is switched on and what it is limited to (`scopes` and `preset`, and `projectIds`: the projects it is made for, null for every project). The secret of a key is never part of the list. Only accessible by organization owners and admins with MANAGE_API_KEYS permission.  A partner's home workspace lists the partner's keys, which start with `wgt_prt_`; every other workspace lists keys that start with `wdg_org_`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\OrganizationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$org_id = 'org_id_example'; // string | Organization ID

try {
    $result = $apiInstance->getOrganizationApiKeys($org_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationsApi->getOrganizationApiKeys: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **org_id** | **string**| Organization ID | |

### Return type

[**\WidgeticApi\Model\GetOrganizationApiKeys200Response**](../Model/GetOrganizationApiKeys200Response.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getOrganizationDomains()`

```php
getOrganizationDomains($org_id): \WidgeticApi\Model\GetOrganizationDomains200Response
```

Get Organization Allowed Domains

Lists the websites on a workspace's own list, newest first. It is the list Widgetic checks when a widget of the workspace is embedded: when it holds at least one website, the widget is shown on those websites (and on Widgetic's own) and nowhere else; when it is empty, the widget can be shown anywhere. A partner's home workspace also has the websites set on the partner record by Widgetic added to its list, and those are not in this answer. The answer holds the whole list, however long it is: a partner's list has no limit.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\OrganizationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$org_id = 'org_id_example'; // string | Organization ID

try {
    $result = $apiInstance->getOrganizationDomains($org_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationsApi->getOrganizationDomains: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **org_id** | **string**| Organization ID | |

### Return type

[**\WidgeticApi\Model\GetOrganizationDomains200Response**](../Model/GetOrganizationDomains200Response.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listOrganizationTranslations()`

```php
listOrganizationTranslations($org_id, $status, $project_id, $x_managed_user_id, $x_managed_user_external_id): \WidgeticApi\Model\TranslationListResponse
```

List Organization Translations

Get the translation experiments of the organization that the caller can open: the translations of the projects they are part of. Each translation names its project (`projectId`). A key or a connection given selected projects lists the translations of those projects only. Send `projectId` to list the translations of one project.  Called for one managed user (`X-Managed-User-Id` or `X-Managed-User-External-Id`), it lists that customer's translations and no others. Called without one, it lists the translations of the projects the caller can open in the workspace. A customer's translations are filed in that customer's own project, which is not one of those, so only a call made for that customer lists them. In a partner's own workspace each translation says whose it is (`managedUserId`, `managedUserExternalId`).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\OrganizationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$org_id = 'org_id_example'; // string | Organization ID
$status = 'status_example'; // string | Filter by translation status
$project_id = 'project_id_example'; // string | List only the translations of this project. Without it the list covers every project of the workspace the caller can open.
$x_managed_user_id = 3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90; // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.
$x_managed_user_external_id = customer-1042; // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.

try {
    $result = $apiInstance->listOrganizationTranslations($org_id, $status, $project_id, $x_managed_user_id, $x_managed_user_external_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationsApi->listOrganizationTranslations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **org_id** | **string**| Organization ID | |
| **status** | **string**| Filter by translation status | [optional] |
| **project_id** | **string**| List only the translations of this project. Without it the list covers every project of the workspace the caller can open. | [optional] |
| **x_managed_user_id** | **string**| The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |
| **x_managed_user_external_id** | **string**| Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |

### Return type

[**\WidgeticApi\Model\TranslationListResponse**](../Model/TranslationListResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateOrganizationApiKey()`

```php
updateOrganizationApiKey($org_id, $key_id, $update_organization_api_key_request): \WidgeticApi\Model\OrganizationApiKeyResponse
```

Update Organization API Key

Update an organization API key (name, active status). The secret, the expiry and the scopes of a key cannot be changed: to widen a key, make a new one. Only a key with full access can make this request: a key limited to some scopes is refused with 403 and the code `API_KEY_SCOPE_MISSING`. Only accessible by organization owners and admins with MANAGE_API_KEYS permission.  Renaming and switching off can be done with an API key. Switching a key on needs a person signed in on widgetic.com: a request that asks for it with an API key or an SDK token is refused with 403. The dashboard asks for the account's password again before it switches a key on, as it does before it makes one.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\OrganizationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$org_id = 'org_id_example'; // string | Organization ID
$key_id = 'key_id_example'; // string | API key ID
$update_organization_api_key_request = new \WidgeticApi\Model\UpdateOrganizationApiKeyRequest(); // \WidgeticApi\Model\UpdateOrganizationApiKeyRequest

try {
    $result = $apiInstance->updateOrganizationApiKey($org_id, $key_id, $update_organization_api_key_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationsApi->updateOrganizationApiKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **org_id** | **string**| Organization ID | |
| **key_id** | **string**| API key ID | |
| **update_organization_api_key_request** | [**\WidgeticApi\Model\UpdateOrganizationApiKeyRequest**](../Model/UpdateOrganizationApiKeyRequest.md)|  | |

### Return type

[**\WidgeticApi\Model\OrganizationApiKeyResponse**](../Model/OrganizationApiKeyResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateOrganizationDomain()`

```php
updateOrganizationDomain($org_id, $domain_id, $update_domain_request): \WidgeticApi\Model\UpdateOrganizationDomainResponse
```

Update Organization Allowed Domain

Updates an existing domain in the organization's allowed domains list

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\OrganizationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$org_id = 'org_id_example'; // string | Organization ID
$domain_id = 'domain_id_example'; // string | Domain ID
$update_domain_request = new \WidgeticApi\Model\UpdateDomainRequest(); // \WidgeticApi\Model\UpdateDomainRequest

try {
    $result = $apiInstance->updateOrganizationDomain($org_id, $domain_id, $update_domain_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationsApi->updateOrganizationDomain: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **org_id** | **string**| Organization ID | |
| **domain_id** | **string**| Domain ID | |
| **update_domain_request** | [**\WidgeticApi\Model\UpdateDomainRequest**](../Model/UpdateDomainRequest.md)|  | |

### Return type

[**\WidgeticApi\Model\UpdateOrganizationDomainResponse**](../Model/UpdateOrganizationDomainResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

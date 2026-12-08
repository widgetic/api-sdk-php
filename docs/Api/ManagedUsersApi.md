# WidgeticApi\ManagedUsersApi

All URIs are relative to https://api.widgetic.com/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**copyPresetForManagedUser()**](ManagedUsersApi.md#copyPresetForManagedUser) | **POST** /managed-users/{id}/presets/{key}/copy | Give a managed user a copy of one of your presets |
| [**createCompositionFromPreset()**](ManagedUsersApi.md#createCompositionFromPreset) | **POST** /managed-users/{id}/presets/{key}/composition | Create a composition from one of your presets in one call |
| [**createManagedUser()**](ManagedUsersApi.md#createManagedUser) | **POST** /managed-users | Create Managed User |
| [**createManagedUserEditorSession()**](ManagedUsersApi.md#createManagedUserEditorSession) | **POST** /managed-users/{id}/editor-sessions | Create an editor session for a managed user |
| [**deleteManagedUser()**](ManagedUsersApi.md#deleteManagedUser) | **DELETE** /managed-users/{id} | Delete Managed User |
| [**getAllManagedUsers()**](ManagedUsersApi.md#getAllManagedUsers) | **GET** /managed-users | Get Managed Users |
| [**getManagedUserById()**](ManagedUsersApi.md#getManagedUserById) | **GET** /managed-users/{id} | Get Managed User By ID |
| [**getManagedUserDesignDefaults()**](ManagedUsersApi.md#getManagedUserDesignDefaults) | **GET** /managed-users/{id}/design-defaults | Read design defaults for one managed user |
| [**getManagedUserLimits()**](ManagedUsersApi.md#getManagedUserLimits) | **GET** /managed-users/{id}/limits | Read monthly credit cap and usage for one managed user |
| [**getManagedUserStorageUsage()**](ManagedUsersApi.md#getManagedUserStorageUsage) | **GET** /managed-users/{id}/storage-usage | Storage used by one managed user&#39;s uploads |
| [**getManagedUserUsage()**](ManagedUsersApi.md#getManagedUserUsage) | **GET** /managed-users/{id}/usage | What a managed user&#39;s editor sessions spent |
| [**getManagedUsersByManagerId()**](ManagedUsersApi.md#getManagedUsersByManagerId) | **GET** /users/{managerId}/managed-users | Get Managed Users By Manager |
| [**listManagedUserEntries()**](ManagedUsersApi.md#listManagedUserEntries) | **GET** /managed-users/{id}/entries | List entries across a managed user&#39;s compositions |
| [**revokeManagedUserEditorSession()**](ManagedUsersApi.md#revokeManagedUserEditorSession) | **DELETE** /managed-users/{id}/editor-sessions/{sessionId} | End one editor session of a managed user |
| [**revokeManagedUserEditorSessions()**](ManagedUsersApi.md#revokeManagedUserEditorSessions) | **DELETE** /managed-users/{id}/editor-sessions | End every editor session of a managed user |
| [**setManagedUserDesignDefaults()**](ManagedUsersApi.md#setManagedUserDesignDefaults) | **PUT** /managed-users/{id}/design-defaults | Set or clear design defaults for one managed user |
| [**setManagedUserLimits()**](ManagedUsersApi.md#setManagedUserLimits) | **PUT** /managed-users/{id}/limits | Set or clear the monthly credit cap for one managed user |
| [**updateManagedUser()**](ManagedUsersApi.md#updateManagedUser) | **PUT** /managed-users/{id} | Update Managed User |


## `copyPresetForManagedUser()`

```php
copyPresetForManagedUser($id, $key, $idempotency_key, $copy_partner_preset_request): \WidgeticApi\Model\PartnerPresetCopyResponse
```

Give a managed user a copy of one of your presets

Copies the preset `key` (see `setPartnerPreset`) onto a new canvas for one of your managed users, so their Widget Creator opens on a widget of their own that starts from yours. The copy is a draft widget in your account, filed under the managed user: `getAllWidgets` with `managedUserId` lists it, and no other managed user's editor can reach it.  The copy carries the preset's code, design and content schemas, and thumbnail, and starts from a fork of its code repository, so the user's chat edits begin where yours left off. It does not carry the preset's database or its compositions. It is not a preset itself, and changing or removing the preset afterwards never touches it.  To start a composition (the content and design editor) instead, you do not need a copy: call `createComposition` with the preset's `widgetId` (from `listPartnerPresets`) and the managed user.  The `Idempotency-Key` header is required (`400` without it). Send the same key when you retry, so one copy is made, not two. A copy that could not be made leaves nothing behind (503 `PRESET_COPY_FAILED`).  The managed user must be yours and active.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | The managed user to give the copy to (Widgetic's id for the user)
$key = 'key_example'; // string | The key of the preset to copy
$idempotency_key = 9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d; // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
$copy_partner_preset_request = new \WidgeticApi\Model\CopyPartnerPresetRequest(); // \WidgeticApi\Model\CopyPartnerPresetRequest

try {
    $result = $apiInstance->copyPresetForManagedUser($id, $key, $idempotency_key, $copy_partner_preset_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->copyPresetForManagedUser: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| The managed user to give the copy to (Widgetic&#39;s id for the user) | |
| **key** | **string**| The key of the preset to copy | |
| **idempotency_key** | **string**| Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | |
| **copy_partner_preset_request** | [**\WidgeticApi\Model\CopyPartnerPresetRequest**](../Model/CopyPartnerPresetRequest.md)|  | [optional] |

### Return type

[**\WidgeticApi\Model\PartnerPresetCopyResponse**](../Model/PartnerPresetCopyResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createCompositionFromPreset()`

```php
createCompositionFromPreset($id, $key, $idempotency_key, $create_composition_from_preset_request): \WidgeticApi\Model\CompositionResponse
```

Create a composition from one of your presets in one call

Validates the name, optional content, design, embed settings and locale, then creates a draft composition filed under the managed user, built on the preset's widget, in a single insert. A failure never leaves a half-made composition.  The preset's widget must be published. The managed user must be yours and active.  A widget that keeps what visitors send (a form, a vote, a rating) declares its tables in its own source (`src/lib/meta/database.json`); they are made for the composition here, in a schema of its own, as the widget was when it was last published. A widget that keeps nothing leaves the composition without tables. If the tables cannot be made just now, or the widget's file cannot be used, the composition is still created (`201`) and `meta.warnings` says why; the tables are made the next time the widget is generated.  The `Idempotency-Key` header is required (`400` without it). Send the same key when you retry, so one composition is created, not two.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$key = 'key_example'; // string
$idempotency_key = 9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d; // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
$create_composition_from_preset_request = {"name":"Customer rating page","embedSettings":{"width":640,"height":480},"locale":"fr-FR"}; // \WidgeticApi\Model\CreateCompositionFromPresetRequest

try {
    $result = $apiInstance->createCompositionFromPreset($id, $key, $idempotency_key, $create_composition_from_preset_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->createCompositionFromPreset: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **key** | **string**|  | |
| **idempotency_key** | **string**| Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | |
| **create_composition_from_preset_request** | [**\WidgeticApi\Model\CreateCompositionFromPresetRequest**](../Model/CreateCompositionFromPresetRequest.md)|  | |

### Return type

[**\WidgeticApi\Model\CompositionResponse**](../Model/CompositionResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createManagedUser()`

```php
createManagedUser($idempotency_key, $new_managed_user): \WidgeticApi\Model\ManagedUserResponse
```

Create Managed User

Creates a new managed user for a partner account.  The `Idempotency-Key` header is required (`400` without it). Send the same key when you retry, so one managed user is created, not two.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$idempotency_key = 9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d; // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
$new_managed_user = {"externalId":"external-user-123","metadata":{"firstName":"John","lastName":"Doe","role":"editor"}}; // \WidgeticApi\Model\NewManagedUser

try {
    $result = $apiInstance->createManagedUser($idempotency_key, $new_managed_user);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->createManagedUser: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotency_key** | **string**| Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | |
| **new_managed_user** | [**\WidgeticApi\Model\NewManagedUser**](../Model/NewManagedUser.md)|  | |

### Return type

[**\WidgeticApi\Model\ManagedUserResponse**](../Model/ManagedUserResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createManagedUserEditorSession()`

```php
createManagedUserEditorSession($id, $new_editor_session): \WidgeticApi\Model\EditorSessionResponse
```

Create an editor session for a managed user

Makes a short-lived credential that lets the browser of ONE of your managed users use Widgetic's editor pieces, such as the File Browser and the Composition Editor, without your API key ever reaching that browser. Call this from your server when the page that hosts the editor opens, and hand the `token` in the answer to that page.  The token is shown once. It starts with `wgt_ses_` and the browser sends it as `Authorization: Bearer <token>`. It can do only what the `surfaces` you name allow, and only for this managed user:  - `files`: upload a file (`uploadFile`) and list the files uploaded for this user (`listUploads`). Every   file is filed for this user and stored in your own storage destination, never in Widgetic's: a file a   customer uploads is yours to keep, and takes none of your storage allowance. Partner storage is not   optional, so no session, whatever its surfaces, can be made until you have set a destination   (`setPartnerStorageDestination`); until then it is refused with 409 and `PARTNER_STORAGE_REQUIRED`, and   when the destination cannot be used with 503 and `STORAGE_DESTINATION_UNAVAILABLE`. A destination you   remove after the session was made stops its uploads too (the same 409; the browser is only told that   the feature is not available right now). To keep a customer from uploading, leave `files` out of the   session and hand the editors your own media library instead (`mediaLibrary`). - `editor`: edit one of this user's compositions: read it (`getCompositionById`, its content, design,   embed settings and schemas), check a content change (`validateCompositionContent`), and change its   name, content, design and embed settings (`updateComposition`, `setDynamicContent`). For a widget that   answers visitors' questions from documents (the `ai-answers` adapter), it also lists those documents,   adds one as text or as a file (a text file or a picture; a PDF once PDFs are read), and removes one   (`getAiAnswersKnowledge`, `addAiAnswersKnowledgeDocument`, `addAiAnswersKnowledgeFile`,   `removeAiAnswersKnowledgeDocument`); adding costs no credits, and is limited for each of your users   separately. The embed options have a chat beside them too (the Embed editor): the page sends the   messages itself (they are not an operation you call), and the assistant reads and sets only the embed   options of the composition that is open. Its messages use none of your credits (30 a minute for each   of your users). It can reach   only compositions you created for this managed user (tag them with `managedUserId` when you create   them); any other composition, including another of your users', answers 404. - `creator`: use Widgetic's Widget Creator for this user, including its AI. Draw on canvases and save   them (`getAllCanvases`, `getCanvas`, `createCanvas`, `updateCanvas`, `previewDeleteCanvas`,   `deleteCanvas`); make, change, copy and delete the widgets on them (`createWidget`, `getWidgets`,   `getWidgetsBatch`, `updateWidget`, `uploadWidgetThumbnail`, `duplicateWidget`, `deleteWidget`);   list and make the compositions of a widget it built (`getAllCompositions`, `createComposition`), which   is how it shows the widget with sample values; keep the   conversation of each widget (`getConversationsByWidgetId`, `createConversationForWidget`,   `updateConversation`, `getMessages`, `createMessage`, `updateMessage`, `restoreCheckpoint`); and read a   widget's schemas and give it its repository (`getWidgetContentSchema`, `getWidgetDesignSchema`,   `updateWidgetRepository`). The AI that builds a widget is part of it: list the models   (`listLlmModels`), open the widget's repository (`createRepository`,   `getRepository`), start a generation and follow or cancel it (`generateCode`,   `streamOperationUpdates`, `getOperation`, `cancelOperation`), build and preview the result   (`getWidgetRepositoryHead`, `buildWidgetFromRepo`, `previewWidgetVersion`), publish a   version of the widget and move between its versions (`publishBuiltWidget`,   `getWidgetPublishHistory`, `setWidgetPublishHistoryLive`, `renameWidgetPublishHistoryTitle`), and   turn a stroke or a sentence into a decision (`recognizeShape`, `resolveDesignProperty`). It can   also offer the customer your presets as starting points: read them and ask for a copy for this customer   (`listMyPresets`, `copyMyPreset`; you choose the presets with `setPartnerPreset`).   What the session makes is filed for this managed user, and the lists it reads hold only this user's   canvases, widgets and compositions. It can reach only canvases, widgets, compositions, repositories,   uploaded files and operations made for this managed user (tag the canvases and widgets you create   with `managedUserId`); any other canvas, widget, composition, conversation, message, repository, file   or operation, including another of your users', answers 404. The creator also saves the composition   it is editing (`updateComposition`, from the `editor` surface) and attaches pictures to its chat   (`uploadFile`, from the `files` surface), and the surfaces do not imply one another: to open the   whole creator for a user, ask for `creator`, `editor` and `files` together. A generation or a build   one user starts can be followed and cancelled by that user and by you, never by another of your   users. The AI is paid for by your account, as your own calls are: its credits and allowances are   yours. A session cannot make a widget public (publishing a version does not), file one under a   project or an organization, or set anything the creator does not set: a body with another field is   refused with 403 and `EDITOR_SESSION_FIELD_NOT_ALLOWED`. - `workflows`: use Widgetic's Workflows editor for this user. List their workflows and the compositions   a workflow of theirs can chain (`listWorkspaceWorkflows`, `listWorkspaceWorkflowCompositionOptions`);   list the starting points you offer them and make a workflow from one, which gives the user their own copy   of every widget it chains, a composition of their own on each copy, and a draft   (`listWorkspaceWorkflowPresets`, `createWorkspaceWorkflowFromPreset`; you offer them with   `setPartnerWorkflowPreset`);   make, open, change and delete one (`createWorkspaceWorkflow`, `getWorkspaceWorkflow`,   `saveWorkspaceWorkflow`, `deleteWorkspaceWorkflow`) and copy it (`duplicateWorkspaceWorkflow`); publish   it or discard the changes of its draft (`publishWorkspaceWorkflow`,   `discardWorkspaceWorkflowChanges`); read and restore its versions (`listWorkspaceWorkflowVersions`,   `getWorkspaceWorkflowVersion`, `restoreWorkspaceWorkflowVersion`); pause, resume, archive and unarchive it   (`pauseWorkspaceWorkflow`, `resumeWorkspaceWorkflow`, `archiveWorkspaceWorkflow`,   `unarchiveWorkspaceWorkflow`); and read its counts (`getWorkspaceWorkflowStats`). The editor's assistant   chat, beside the canvas, is part of this surface too: the page sends the messages itself (they are not an   operation you call), and it works for this managed user alone. It reads, tries and changes the draft of the   workflow that is open, from the compositions you made for this managed user, and it does not build widgets,   copy templates, make plans, read Open MCPs or suggest what to type next. Its messages use none of your   credits (30 a minute for each of your users), and a message that names a workflow, a composition or a file   that is not this managed user's answers 404. The workspace in each   path is your partner workspace, the `workspaceId` the session answers with: a session has no other, and a   path that names any other workspace (a team you belong to included) answers 404. What the   session makes is filed for this managed user (`managedUserId`), the lists hold only this user's workflows,   and it can reach only workflows made for this managed user; any other workflow, including one of yours   or of another of your users, answers 404. A workflow can chain only the compositions you made for this   managed user (tag them with `managedUserId`): one that belongs to anybody else is not available, and   publishing a workflow that uses it is refused. What a customer's session reads never says who published a   version. A session cannot set who a workflow belongs   to or which workspace it is in: a body with another field is refused with 403 and   `EDITOR_SESSION_FIELD_NOT_ALLOWED`.  Everything else is refused with 403 and `EDITOR_SESSION_ROUTE_NOT_ALLOWED`: a session cannot read your account, make more sessions, change your presets or delete a composition, and a session without the `creator` surface cannot create or list compositions. Create the composition yourself with your API key, then open the editor on it.  A session ends at `expiresAt` (at most four hours), when you end it (`revokeManagedUserEditorSession`), or when the managed user is switched off or deleted. A managed user can have at most 100 live sessions at once (`429 EDITOR_SESSION_LIMIT_REACHED`). A session that is bound to a web page (`allowedOrigin`) is refused from any other origin.  The AI the session runs is paid for with your credits. Set `maxCredits` to hold the session to a number of them: once its generations have taken that many (a generation that fails is refunded and does not count), the next one is refused with 402 and `EDITOR_SESSION_CREDIT_LIMIT_REACHED`, and the browser is told only that the feature is not available right now. Without it, the limit Widgetic has set for your account applies when it has set one (the same limit for every session you make, and `maxCredits: null` asks for none), and otherwise the credits of your account are the only ceiling. What each of your users' sessions has spent is in `getManagedUserUsage`.  Each call makes a new session. It does not take an `Idempotency-Key`: the answer holds the token, and the token is never stored where a retry could read it back. The answer is sent with `Cache-Control: no-store`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | The managed user the session is for (Widgetic's id for the user)
$new_editor_session = new \WidgeticApi\Model\NewEditorSession(); // \WidgeticApi\Model\NewEditorSession

try {
    $result = $apiInstance->createManagedUserEditorSession($id, $new_editor_session);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->createManagedUserEditorSession: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| The managed user the session is for (Widgetic&#39;s id for the user) | |
| **new_editor_session** | [**\WidgeticApi\Model\NewEditorSession**](../Model/NewEditorSession.md)|  | |

### Return type

[**\WidgeticApi\Model\EditorSessionResponse**](../Model/EditorSessionResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteManagedUser()`

```php
deleteManagedUser($id): \WidgeticApi\Model\ManagedUserRemovalResponse
```

Delete Managed User

Deletes a managed user by ID. Its editor sessions end with it. What was filed under it (compositions, widgets, uploads) stays in your account, untagged.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID of the managed user to delete

try {
    $result = $apiInstance->deleteManagedUser($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->deleteManagedUser: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID of the managed user to delete | |

### Return type

[**\WidgeticApi\Model\ManagedUserRemovalResponse**](../Model/ManagedUserRemovalResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAllManagedUsers()`

```php
getAllManagedUsers($page, $size, $sort, $search, $cursor, $include, $external_id): \WidgeticApi\Model\GetAllManagedUsers200Response
```

Get Managed Users

Retrieve the managed users you manage (your end users), with pagination support. (Admins see every partner's managed users.) Search them by your own id, name or email (`search`), order them by their last activity (`sort=lastActivityAt:desc`), ask for what each has made (`include=counts`), and page through thousands of them by cursor: the `nextCursor` of one page is the `cursor` of the next, and unlike a page number it does not shift when the order changes between two requests.  To find the managed user you registered with your own identifier, send it as `externalId`: the list then holds that one user, or is empty when you have none with this id.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | Page number for pagination
$size = 10; // int | Number of items per page
$sort = 'createdAt:desc'; // string | Sort field and direction, `<field>:<asc|desc>`. The field is `createdAt`, `updatedAt`, `externalId` or `lastActivityAt` (the snake_case spellings `created_at`, `updated_at`, `external_id` and `last_activity_at` work too); `asc` or `desc` alone sorts by `createdAt`. Any other field is a 400.
$search = 'search_example'; // string | Text the managed user's `externalId`, name or email contains, in upper or lower case. Cut to 100 characters. Empty: no search.
$cursor = 'cursor_example'; // string | Where the page before ended: the `nextCursor` that page answered. A request with a cursor returns the page that follows it and ignores `page`. The cursor is made for one `sort` and one `search`; use it with the same ones (a cursor made for another sort is a 400).
$include = 'include_example'; // string | `counts` adds what each managed user has made (`counts`: widgets, compositions, workflows) to every row of the page.
$external_id = 'external_id_example'; // string | Only the managed user registered with this `externalId`, your own identifier for the user. The match is exact: the same letters in the same case. The list holds that user, or is empty (`meta.total` is 0) when none of yours has this id. Send it once, and not empty: a repeated or an empty value is a 400, never a list of everyone.

try {
    $result = $apiInstance->getAllManagedUsers($page, $size, $sort, $search, $cursor, $include, $external_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->getAllManagedUsers: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Page number for pagination | [optional] [default to 1] |
| **size** | **int**| Number of items per page | [optional] [default to 10] |
| **sort** | **string**| Sort field and direction, &#x60;&lt;field&gt;:&lt;asc|desc&gt;&#x60;. The field is &#x60;createdAt&#x60;, &#x60;updatedAt&#x60;, &#x60;externalId&#x60; or &#x60;lastActivityAt&#x60; (the snake_case spellings &#x60;created_at&#x60;, &#x60;updated_at&#x60;, &#x60;external_id&#x60; and &#x60;last_activity_at&#x60; work too); &#x60;asc&#x60; or &#x60;desc&#x60; alone sorts by &#x60;createdAt&#x60;. Any other field is a 400. | [optional] [default to &#39;createdAt:desc&#39;] |
| **search** | **string**| Text the managed user&#39;s &#x60;externalId&#x60;, name or email contains, in upper or lower case. Cut to 100 characters. Empty: no search. | [optional] |
| **cursor** | **string**| Where the page before ended: the &#x60;nextCursor&#x60; that page answered. A request with a cursor returns the page that follows it and ignores &#x60;page&#x60;. The cursor is made for one &#x60;sort&#x60; and one &#x60;search&#x60;; use it with the same ones (a cursor made for another sort is a 400). | [optional] |
| **include** | **string**| &#x60;counts&#x60; adds what each managed user has made (&#x60;counts&#x60;: widgets, compositions, workflows) to every row of the page. | [optional] |
| **external_id** | **string**| Only the managed user registered with this &#x60;externalId&#x60;, your own identifier for the user. The match is exact: the same letters in the same case. The list holds that user, or is empty (&#x60;meta.total&#x60; is 0) when none of yours has this id. Send it once, and not empty: a repeated or an empty value is a 400, never a list of everyone. | [optional] |

### Return type

[**\WidgeticApi\Model\GetAllManagedUsers200Response**](../Model/GetAllManagedUsers200Response.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getManagedUserById()`

```php
getManagedUserById($id): \WidgeticApi\Model\ManagedUserResponse
```

Get Managed User By ID

Retrieves a specific managed user by ID.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID of the managed user to retrieve

try {
    $result = $apiInstance->getManagedUserById($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->getManagedUserById: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID of the managed user to retrieve | |

### Return type

[**\WidgeticApi\Model\ManagedUserResponse**](../Model/ManagedUserResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getManagedUserDesignDefaults()`

```php
getManagedUserDesignDefaults($id): \WidgeticApi\Model\DesignDefaultsResponse
```

Read design defaults for one managed user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getManagedUserDesignDefaults($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->getManagedUserDesignDefaults: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\WidgeticApi\Model\DesignDefaultsResponse**](../Model/DesignDefaultsResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getManagedUserLimits()`

```php
getManagedUserLimits($id): \WidgeticApi\Model\ManagedUserLimitsResponse
```

Read monthly credit cap and usage for one managed user

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getManagedUserLimits($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->getManagedUserLimits: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\WidgeticApi\Model\ManagedUserLimitsResponse**](../Model/ManagedUserLimitsResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getManagedUserStorageUsage()`

```php
getManagedUserStorageUsage($id): \WidgeticApi\Model\GetManagedUserStorageUsage200Response
```

Storage used by one managed user's uploads

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getManagedUserStorageUsage($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->getManagedUserStorageUsage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\WidgeticApi\Model\GetManagedUserStorageUsage200Response**](../Model/GetManagedUserStorageUsage200Response.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getManagedUserUsage()`

```php
getManagedUserUsage($id, $start_date, $end_date): \WidgeticApi\Model\ManagedUserUsageResponse
```

What a managed user's editor sessions spent

Says how many credits the editor sessions of one of your managed users took from your account over a period, in total and for each operation. A generation costs one credit, taken from your account when it starts; one that fails is refunded and is counted as refunded, not as spent.  Only what was spent through editor sessions is here, and only since usage was first recorded: what you spend with your API key, and anything from before, is not. Use it to see which of your users spend the most, or to charge them for it. To hold one session to a number of credits, set `max_credits` when you make it (`createManagedUserEditorSession`).  The period runs from `startDate` (included) to `endDate` (not included): the 30 days before now when you give neither, and at most 366 days. A date without a time is midnight UTC at the start of that day, so for all of October give `startDate=2026-10-01` and `endDate=2026-11-01`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | The managed user whose usage you want (Widgetic's id for the user)
$start_date = 'start_date_example'; // string | Start of the period, included: an ISO 8601 date (`2026-10-01`) or date-time with its offset (`2026-10-01T08:00:00Z`). Default: 30 days before `endDate`.
$end_date = 'end_date_example'; // string | End of the period, not included, in the same forms. Default: now. It must be after `startDate`, by at most 366 days.

try {
    $result = $apiInstance->getManagedUserUsage($id, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->getManagedUserUsage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| The managed user whose usage you want (Widgetic&#39;s id for the user) | |
| **start_date** | **string**| Start of the period, included: an ISO 8601 date (&#x60;2026-10-01&#x60;) or date-time with its offset (&#x60;2026-10-01T08:00:00Z&#x60;). Default: 30 days before &#x60;endDate&#x60;. | [optional] |
| **end_date** | **string**| End of the period, not included, in the same forms. Default: now. It must be after &#x60;startDate&#x60;, by at most 366 days. | [optional] |

### Return type

[**\WidgeticApi\Model\ManagedUserUsageResponse**](../Model/ManagedUserUsageResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getManagedUsersByManagerId()`

```php
getManagedUsersByManagerId($manager_id, $page, $size, $sort, $external_id): \WidgeticApi\Model\GetManagedUsersByManagerIdResponse
```

Get Managed Users By Manager

Retrieve managed users for a specific manager with pagination support. Send `externalId` to find the one registered with your own identifier for the user.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$manager_id = 'manager_id_example'; // string | ID of the manager
$page = 1; // int | Page number for pagination
$size = 10; // int | Number of items per page
$sort = 'createdAt:desc'; // string | Sort field and direction, `<field>:<asc|desc>`. The field is `createdAt`, `updatedAt` or `externalId` (the snake_case spellings `created_at`, `updated_at` and `external_id` work too); `asc` or `desc` alone sorts by `createdAt`. Any other field is a 400.
$external_id = 'external_id_example'; // string | Only the managed user registered with this `externalId`, your own identifier for the user. The match is exact: the same letters in the same case. The list holds that user, or is empty (`total` is 0) when none of yours has this id. Send it once, and not empty: a repeated or an empty value is a 400, never a list of everyone.

try {
    $result = $apiInstance->getManagedUsersByManagerId($manager_id, $page, $size, $sort, $external_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->getManagedUsersByManagerId: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **manager_id** | **string**| ID of the manager | |
| **page** | **int**| Page number for pagination | [optional] [default to 1] |
| **size** | **int**| Number of items per page | [optional] [default to 10] |
| **sort** | **string**| Sort field and direction, &#x60;&lt;field&gt;:&lt;asc|desc&gt;&#x60;. The field is &#x60;createdAt&#x60;, &#x60;updatedAt&#x60; or &#x60;externalId&#x60; (the snake_case spellings &#x60;created_at&#x60;, &#x60;updated_at&#x60; and &#x60;external_id&#x60; work too); &#x60;asc&#x60; or &#x60;desc&#x60; alone sorts by &#x60;createdAt&#x60;. Any other field is a 400. | [optional] [default to &#39;createdAt:desc&#39;] |
| **external_id** | **string**| Only the managed user registered with this &#x60;externalId&#x60;, your own identifier for the user. The match is exact: the same letters in the same case. The list holds that user, or is empty (&#x60;total&#x60; is 0) when none of yours has this id. Send it once, and not empty: a repeated or an empty value is a 400, never a list of everyone. | [optional] |

### Return type

[**\WidgeticApi\Model\GetManagedUsersByManagerIdResponse**](../Model/GetManagedUsersByManagerIdResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listManagedUserEntries()`

```php
listManagedUserEntries($id, $composition_id, $table, $limit, $order, $since, $until, $cursor, $context, $filter): \WidgeticApi\Model\ManagedUserEntriesPageSuccess
```

List entries across a managed user's compositions

Merges eligible tables (time and id columns) across the managed user's compositions in global time order, then compositionId, table, and id (byte order). Only tables with both a time and an id column take part. Rate limit 30 requests per minute.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$composition_id = 'composition_id_example'; // string
$table = 'table_example'; // string
$limit = 25; // int
$order = 'desc'; // string | `desc` (the default) lists the newest entry first, `asc` the oldest. Entries are sorted by their time, then by their id (compared as text, byte by byte) in the same direction, so the order of two entries made at the same instant is always the same; an entry with no time counts as the oldest. A table with no time column is sorted by its id. The managed-user feed sorts by time, then by composition id, table and id.
$since = new \DateTime("2013-10-20T19:20:30+01:00"); // \DateTime | Only entries made at this time or later: `since` is INCLUSIVE (an entry made at exactly `since` is returned). A date and time with an offset, such as `2026-10-01T00:00:00Z`; anything else answers 400 `INVALID_SINCE`. An entry with no time never matches, and a table with no time column answers 400 `ENTRY_TABLE_HAS_NO_TIME`.
$until = new \DateTime("2013-10-20T19:20:30+01:00"); // \DateTime | Only entries made before this time: `until` is EXCLUSIVE (an entry made at exactly `until` is NOT returned), so `since=A&until=B` followed by `since=B&until=C` counts every entry once. Same form and same refusals as `since` (400 `INVALID_UNTIL`).
$cursor = 'cursor_example'; // string
$context = array('key' => 'context_example'); // array<string,string> | Host context filters as `context[key]=value` (max 5 keys, counting dotted `context.key` too). Use `column.<name>=value` for columns whose names collide with reserved parameters.
$filter = array('key' => 'filter_example'); // array<string,string> | Column filters as `filter[columnName]=value` (same meaning as bare `columnName=value` or `column.columnName=value`; max 10 column filters counting all spellings). A plain `filter=value` still filters a column named `filter`.

try {
    $result = $apiInstance->listManagedUserEntries($id, $composition_id, $table, $limit, $order, $since, $until, $cursor, $context, $filter);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->listManagedUserEntries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **composition_id** | **string**|  | [optional] |
| **table** | **string**|  | [optional] |
| **limit** | **int**|  | [optional] [default to 25] |
| **order** | **string**| &#x60;desc&#x60; (the default) lists the newest entry first, &#x60;asc&#x60; the oldest. Entries are sorted by their time, then by their id (compared as text, byte by byte) in the same direction, so the order of two entries made at the same instant is always the same; an entry with no time counts as the oldest. A table with no time column is sorted by its id. The managed-user feed sorts by time, then by composition id, table and id. | [optional] [default to &#39;desc&#39;] |
| **since** | **\DateTime**| Only entries made at this time or later: &#x60;since&#x60; is INCLUSIVE (an entry made at exactly &#x60;since&#x60; is returned). A date and time with an offset, such as &#x60;2026-10-01T00:00:00Z&#x60;; anything else answers 400 &#x60;INVALID_SINCE&#x60;. An entry with no time never matches, and a table with no time column answers 400 &#x60;ENTRY_TABLE_HAS_NO_TIME&#x60;. | [optional] |
| **until** | **\DateTime**| Only entries made before this time: &#x60;until&#x60; is EXCLUSIVE (an entry made at exactly &#x60;until&#x60; is NOT returned), so &#x60;since&#x3D;A&amp;until&#x3D;B&#x60; followed by &#x60;since&#x3D;B&amp;until&#x3D;C&#x60; counts every entry once. Same form and same refusals as &#x60;since&#x60; (400 &#x60;INVALID_UNTIL&#x60;). | [optional] |
| **cursor** | **string**|  | [optional] |
| **context** | [**array<string,string>**](../Model/string.md)| Host context filters as &#x60;context[key]&#x3D;value&#x60; (max 5 keys, counting dotted &#x60;context.key&#x60; too). Use &#x60;column.&lt;name&gt;&#x3D;value&#x60; for columns whose names collide with reserved parameters. | [optional] |
| **filter** | [**array<string,string>**](../Model/string.md)| Column filters as &#x60;filter[columnName]&#x3D;value&#x60; (same meaning as bare &#x60;columnName&#x3D;value&#x60; or &#x60;column.columnName&#x3D;value&#x60;; max 10 column filters counting all spellings). A plain &#x60;filter&#x3D;value&#x60; still filters a column named &#x60;filter&#x60;. | [optional] |

### Return type

[**\WidgeticApi\Model\ManagedUserEntriesPageSuccess**](../Model/ManagedUserEntriesPageSuccess.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `revokeManagedUserEditorSession()`

```php
revokeManagedUserEditorSession($id, $session_id): \WidgeticApi\Model\ManagedUserRemovalResponse
```

End one editor session of a managed user

Ends the session at once: its token stops working on the next request (on another server of ours, within a few seconds). Ending a session that has already ended is fine.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | The managed user the session is for
$session_id = 'session_id_example'; // string | The `sessionId` of the session, from `createManagedUserEditorSession`

try {
    $result = $apiInstance->revokeManagedUserEditorSession($id, $session_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->revokeManagedUserEditorSession: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| The managed user the session is for | |
| **session_id** | **string**| The &#x60;sessionId&#x60; of the session, from &#x60;createManagedUserEditorSession&#x60; | |

### Return type

[**\WidgeticApi\Model\ManagedUserRemovalResponse**](../Model/ManagedUserRemovalResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `revokeManagedUserEditorSessions()`

```php
revokeManagedUserEditorSessions($id): \WidgeticApi\Model\RevokeManagedUserEditorSessionsResponse
```

End every editor session of a managed user

Ends all of the managed user's live editor sessions at once, for example when the user signs out of your platform. Their tokens stop working on the next request (on another server of ours, within a few seconds). It is fine to call it for a user who has none.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | The managed user whose sessions end

try {
    $result = $apiInstance->revokeManagedUserEditorSessions($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->revokeManagedUserEditorSessions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| The managed user whose sessions end | |

### Return type

[**\WidgeticApi\Model\RevokeManagedUserEditorSessionsResponse**](../Model/RevokeManagedUserEditorSessionsResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setManagedUserDesignDefaults()`

```php
setManagedUserDesignDefaults($id, $set_partner_design_defaults_request): \WidgeticApi\Model\DesignDefaultsResponse
```

Set or clear design defaults for one managed user

Send `{ \"design\": { ... } }` to store a JSON object (at most 64 KB, nesting depth 32), or `{ \"design\": null }` to remove the override. New compositions for this customer merge this layer over the partner default and under the request body.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$set_partner_design_defaults_request = {"design":{"theme":{"primary":"#336699"}}}; // \WidgeticApi\Model\SetPartnerDesignDefaultsRequest

try {
    $result = $apiInstance->setManagedUserDesignDefaults($id, $set_partner_design_defaults_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->setManagedUserDesignDefaults: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **set_partner_design_defaults_request** | [**\WidgeticApi\Model\SetPartnerDesignDefaultsRequest**](../Model/SetPartnerDesignDefaultsRequest.md)|  | |

### Return type

[**\WidgeticApi\Model\DesignDefaultsResponse**](../Model/DesignDefaultsResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setManagedUserLimits()`

```php
setManagedUserLimits($id, $set_managed_user_limits_request): \WidgeticApi\Model\ManagedUserLimitsResponse
```

Set or clear the monthly credit cap for one managed user

Send monthlyCredits as a whole number from 0 up to 2147483647 to cap what this customer's editor sessions may spend in a UTC calendar month, or null to remove the cap. The cap counts the credits the customer's sessions spent that month (refunded credits do not count) and applies to all of the customer's sessions together, beside any `max_credits` a single session was given. A cap of 0 stops all paid work by this customer until you raise it. The cap starts counting from the first of the month (UTC); a cap set below what was already spent this month stops further work at once.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$set_managed_user_limits_request = {"monthlyCredits":1000}; // \WidgeticApi\Model\SetManagedUserLimitsRequest

try {
    $result = $apiInstance->setManagedUserLimits($id, $set_managed_user_limits_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->setManagedUserLimits: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **set_managed_user_limits_request** | [**\WidgeticApi\Model\SetManagedUserLimitsRequest**](../Model/SetManagedUserLimitsRequest.md)|  | |

### Return type

[**\WidgeticApi\Model\ManagedUserLimitsResponse**](../Model/ManagedUserLimitsResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateManagedUser()`

```php
updateManagedUser($id, $idempotency_key, $update_managed_user): \WidgeticApi\Model\ManagedUserResponse
```

Update Managed User

Updates an existing managed user. Only `externalId`, `metadata` and `isActive` can change, and `metadata` is replaced as a whole, so send all of it. `isActive: false` switches the managed user off: what it already has stays, and nothing new can be filed under it until you send `isActive: true`. Switching it off also ends all of its editor sessions, and they do not come back when you switch it on again.  The `Idempotency-Key` header is required (`400` without it).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ManagedUsersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID of the managed user to update
$idempotency_key = 9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d; // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
$update_managed_user = new \WidgeticApi\Model\UpdateManagedUser(); // \WidgeticApi\Model\UpdateManagedUser

try {
    $result = $apiInstance->updateManagedUser($id, $idempotency_key, $update_managed_user);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ManagedUsersApi->updateManagedUser: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID of the managed user to update | |
| **idempotency_key** | **string**| Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | |
| **update_managed_user** | [**\WidgeticApi\Model\UpdateManagedUser**](../Model/UpdateManagedUser.md)|  | |

### Return type

[**\WidgeticApi\Model\ManagedUserResponse**](../Model/ManagedUserResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

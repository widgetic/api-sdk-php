# WidgeticApi\TranslationsApi

All URIs are relative to https://api.widgetic.com/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**addLanguagesToTranslation()**](TranslationsApi.md#addLanguagesToTranslation) | **POST** /translations/{id}/languages | Add new languages to translation experiment |
| [**deleteTranslation()**](TranslationsApi.md#deleteTranslation) | **DELETE** /translations/{id} | Delete a translation experiment |
| [**getLanguagePresets()**](TranslationsApi.md#getLanguagePresets) | **GET** /translations/language-presets | Get language presets for quick selection |
| [**getSupportedLanguages()**](TranslationsApi.md#getSupportedLanguages) | **GET** /translations/supported-languages | Get supported languages |
| [**getTranslation()**](TranslationsApi.md#getTranslation) | **GET** /translations/{id} | Get a specific translation experiment |
| [**getTranslationAnalytics()**](TranslationsApi.md#getTranslationAnalytics) | **GET** /translations/{id}/analytics | Get analytics for translation experiment |
| [**removeLanguageFromTranslation()**](TranslationsApi.md#removeLanguageFromTranslation) | **DELETE** /translations/{id}/languages/{languageCode} | Remove a language from translation experiment |
| [**retranslateExperiment()**](TranslationsApi.md#retranslateExperiment) | **POST** /translations/{id}/retranslate | Retranslate language variants |
| [**updateTranslationStatus()**](TranslationsApi.md#updateTranslationStatus) | **PUT** /translations/{id}/status | Update translation experiment status |


## `addLanguagesToTranslation()`

```php
addLanguagesToTranslation($id, $idempotency_key, $add_languages_to_translation_request, $x_managed_user_id, $x_managed_user_external_id): \WidgeticApi\Model\AddLanguagesToTranslationAnswerResponse
```

Add new languages to translation experiment

Add new languages to an existing translation experiment and start translation. The translation is found by its id, in the workspace it belongs to: you must be a member of that workspace (and, with an API key, the key must belong to it), otherwise the answer is 404. Called for one managed user (`X-Managed-User-Id` or `X-Managed-User-External-Id`), it reaches only that customer's translations: one of another customer, or one made for your own account, answers 404 as if it did not exist. The copies for the new languages are filed under the same customer, so a customer that is switched off cannot add any (`409` `MANAGED_USER_INACTIVE`). The translation is at `data.data`, and `data.message` says what was done.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\TranslationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Translation experiment ID
$idempotency_key = 9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d; // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
$add_languages_to_translation_request = new \WidgeticApi\Model\AddLanguagesToTranslationRequest(); // \WidgeticApi\Model\AddLanguagesToTranslationRequest
$x_managed_user_id = 3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90; // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.
$x_managed_user_external_id = customer-1042; // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.

try {
    $result = $apiInstance->addLanguagesToTranslation($id, $idempotency_key, $add_languages_to_translation_request, $x_managed_user_id, $x_managed_user_external_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TranslationsApi->addLanguagesToTranslation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Translation experiment ID | |
| **idempotency_key** | **string**| Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | |
| **add_languages_to_translation_request** | [**\WidgeticApi\Model\AddLanguagesToTranslationRequest**](../Model/AddLanguagesToTranslationRequest.md)|  | |
| **x_managed_user_id** | **string**| The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |
| **x_managed_user_external_id** | **string**| Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |

### Return type

[**\WidgeticApi\Model\AddLanguagesToTranslationAnswerResponse**](../Model/AddLanguagesToTranslationAnswerResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteTranslation()`

```php
deleteTranslation($id, $x_managed_user_id, $x_managed_user_external_id, $translation_revision_request): \WidgeticApi\Model\DeleteTranslationResponse
```

Delete a translation experiment

Delete a translation experiment and all its variants. The translation is found by its id, in the workspace it belongs to: you must be a member of that workspace (and, with an API key, the key must belong to it), otherwise the answer is 404. Called for one managed user (`X-Managed-User-Id` or `X-Managed-User-External-Id`), it reaches only that customer's translations: one of another customer, or one made for your own account, answers 404 as if it did not exist.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\TranslationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Translation experiment ID
$x_managed_user_id = 3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90; // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.
$x_managed_user_external_id = customer-1042; // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.
$translation_revision_request = new \WidgeticApi\Model\TranslationRevisionRequest(); // \WidgeticApi\Model\TranslationRevisionRequest

try {
    $result = $apiInstance->deleteTranslation($id, $x_managed_user_id, $x_managed_user_external_id, $translation_revision_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TranslationsApi->deleteTranslation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Translation experiment ID | |
| **x_managed_user_id** | **string**| The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |
| **x_managed_user_external_id** | **string**| Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |
| **translation_revision_request** | [**\WidgeticApi\Model\TranslationRevisionRequest**](../Model/TranslationRevisionRequest.md)|  | [optional] |

### Return type

[**\WidgeticApi\Model\DeleteTranslationResponse**](../Model/DeleteTranslationResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLanguagePresets()`

```php
getLanguagePresets(): \WidgeticApi\Model\GetLanguagePresetsAnswerResponse
```

Get language presets for quick selection

Get the predefined groups of languages (EU, APAC, and so on) that can be chosen in one go. The list is the same for everybody, so the call needs no key and takes no customer header.  The groups are at `data.data.presets`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new WidgeticApi\Api\TranslationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->getLanguagePresets();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TranslationsApi->getLanguagePresets: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\WidgeticApi\Model\GetLanguagePresetsAnswerResponse**](../Model/GetLanguagePresetsAnswerResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSupportedLanguages()`

```php
getSupportedLanguages(): \WidgeticApi\Model\GetSupportedLanguagesAnswerResponse
```

Get supported languages

Get all the languages a translation experiment can be made in. The list is the same for everybody, so the call needs no key and takes no customer header.  The languages are at `data.data.languages`, one entry for each language code, and the ones that are chosen by default at `data.data.preselected`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new WidgeticApi\Api\TranslationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->getSupportedLanguages();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TranslationsApi->getSupportedLanguages: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\WidgeticApi\Model\GetSupportedLanguagesAnswerResponse**](../Model/GetSupportedLanguagesAnswerResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getTranslation()`

```php
getTranslation($id, $x_managed_user_id, $x_managed_user_external_id): \WidgeticApi\Model\TranslationAnswerResponse
```

Get a specific translation experiment

Get details of a specific translation experiment. The translation is found by its id, in the workspace it belongs to: you must be a member of that workspace (and, with an API key, the key must belong to it), otherwise the answer is 404. Called for one managed user (`X-Managed-User-Id` or `X-Managed-User-External-Id`), it reaches only that customer's translations: one of another customer, or one made for your own account, answers 404 as if it did not exist. The translation is at `data.data`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\TranslationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Translation experiment ID
$x_managed_user_id = 3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90; // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.
$x_managed_user_external_id = customer-1042; // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.

try {
    $result = $apiInstance->getTranslation($id, $x_managed_user_id, $x_managed_user_external_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TranslationsApi->getTranslation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Translation experiment ID | |
| **x_managed_user_id** | **string**| The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |
| **x_managed_user_external_id** | **string**| Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |

### Return type

[**\WidgeticApi\Model\TranslationAnswerResponse**](../Model/TranslationAnswerResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getTranslationAnalytics()`

```php
getTranslationAnalytics($id, $period, $x_managed_user_id, $x_managed_user_external_id): \WidgeticApi\Model\GetTranslationAnalyticsAnswerResponse
```

Get analytics for translation experiment

Get comparative analytics across all language variants in a translation experiment. The translation is found by its id, in the workspace it belongs to: you must be a member of that workspace (and, with an API key, the key must belong to it), otherwise the answer is 404. Called for one managed user (`X-Managed-User-Id` or `X-Managed-User-External-Id`), it reaches only that customer's translations: one of another customer, or one made for your own account, answers 404 as if it did not exist. The figures are at `data.data`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\TranslationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Translation experiment ID
$period = '30d'; // string | Time period for analytics
$x_managed_user_id = 3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90; // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.
$x_managed_user_external_id = customer-1042; // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.

try {
    $result = $apiInstance->getTranslationAnalytics($id, $period, $x_managed_user_id, $x_managed_user_external_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TranslationsApi->getTranslationAnalytics: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Translation experiment ID | |
| **period** | **string**| Time period for analytics | [optional] [default to &#39;30d&#39;] |
| **x_managed_user_id** | **string**| The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |
| **x_managed_user_external_id** | **string**| Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |

### Return type

[**\WidgeticApi\Model\GetTranslationAnalyticsAnswerResponse**](../Model/GetTranslationAnalyticsAnswerResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `removeLanguageFromTranslation()`

```php
removeLanguageFromTranslation($id, $language_code, $x_managed_user_id, $x_managed_user_external_id, $translation_revision_request): \WidgeticApi\Model\RemoveLanguageFromTranslationAnswerResponse
```

Remove a language from translation experiment

Remove a specific language from a translation experiment. The translation is found by its id, in the workspace it belongs to: you must be a member of that workspace (and, with an API key, the key must belong to it), otherwise the answer is 404. Called for one managed user (`X-Managed-User-Id` or `X-Managed-User-External-Id`), it reaches only that customer's translations: one of another customer, or one made for your own account, answers 404 as if it did not exist. The translation is at `data.data`, and `data.message` says what was done.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\TranslationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Translation experiment ID
$language_code = 'language_code_example'; // string | Language code to remove (e.g., 'es', 'fr')
$x_managed_user_id = 3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90; // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.
$x_managed_user_external_id = customer-1042; // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.
$translation_revision_request = new \WidgeticApi\Model\TranslationRevisionRequest(); // \WidgeticApi\Model\TranslationRevisionRequest

try {
    $result = $apiInstance->removeLanguageFromTranslation($id, $language_code, $x_managed_user_id, $x_managed_user_external_id, $translation_revision_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TranslationsApi->removeLanguageFromTranslation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Translation experiment ID | |
| **language_code** | **string**| Language code to remove (e.g., &#39;es&#39;, &#39;fr&#39;) | |
| **x_managed_user_id** | **string**| The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |
| **x_managed_user_external_id** | **string**| Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |
| **translation_revision_request** | [**\WidgeticApi\Model\TranslationRevisionRequest**](../Model/TranslationRevisionRequest.md)|  | [optional] |

### Return type

[**\WidgeticApi\Model\RemoveLanguageFromTranslationAnswerResponse**](../Model/RemoveLanguageFromTranslationAnswerResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `retranslateExperiment()`

```php
retranslateExperiment($id, $idempotency_key, $x_managed_user_id, $x_managed_user_external_id, $retranslate_experiment_request): \WidgeticApi\Model\RetranslateExperimentResponse
```

Retranslate language variants

Redo translations for existing language variants. The translation is found by its id, in the workspace it belongs to: you must be a member of that workspace (and, with an API key, the key must belong to it), otherwise the answer is 404. Called for one managed user (`X-Managed-User-Id` or `X-Managed-User-External-Id`), it reaches only that customer's translations: one of another customer, or one made for your own account, answers 404 as if it did not exist.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\TranslationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Translation experiment ID
$idempotency_key = 9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d; // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
$x_managed_user_id = 3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90; // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.
$x_managed_user_external_id = customer-1042; // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.
$retranslate_experiment_request = new \WidgeticApi\Model\RetranslateExperimentRequest(); // \WidgeticApi\Model\RetranslateExperimentRequest

try {
    $result = $apiInstance->retranslateExperiment($id, $idempotency_key, $x_managed_user_id, $x_managed_user_external_id, $retranslate_experiment_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TranslationsApi->retranslateExperiment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Translation experiment ID | |
| **idempotency_key** | **string**| Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | |
| **x_managed_user_id** | **string**| The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |
| **x_managed_user_external_id** | **string**| Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |
| **retranslate_experiment_request** | [**\WidgeticApi\Model\RetranslateExperimentRequest**](../Model/RetranslateExperimentRequest.md)|  | [optional] |

### Return type

[**\WidgeticApi\Model\RetranslateExperimentResponse**](../Model/RetranslateExperimentResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateTranslationStatus()`

```php
updateTranslationStatus($id, $idempotency_key, $update_translation_status_request, $x_managed_user_id, $x_managed_user_external_id): \WidgeticApi\Model\UpdateTranslationStatusAnswerResponse
```

Update translation experiment status

Update the status of a translation experiment (active, paused, draft, completed). The translation is found by its id, in the workspace it belongs to: you must be a member of that workspace (and, with an API key, the key must belong to it), otherwise the answer is 404. Called for one managed user (`X-Managed-User-Id` or `X-Managed-User-External-Id`), it reaches only that customer's translations: one of another customer, or one made for your own account, answers 404 as if it did not exist. The translation is at `data.data`, and `data.message` says what was done.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\TranslationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Translation experiment ID
$idempotency_key = 9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d; // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
$update_translation_status_request = new \WidgeticApi\Model\UpdateTranslationStatusRequest(); // \WidgeticApi\Model\UpdateTranslationStatusRequest
$x_managed_user_id = 3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90; // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.
$x_managed_user_external_id = customer-1042; // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.

try {
    $result = $apiInstance->updateTranslationStatus($id, $idempotency_key, $update_translation_status_request, $x_managed_user_id, $x_managed_user_external_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TranslationsApi->updateTranslationStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Translation experiment ID | |
| **idempotency_key** | **string**| Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | |
| **update_translation_status_request** | [**\WidgeticApi\Model\UpdateTranslationStatusRequest**](../Model/UpdateTranslationStatusRequest.md)|  | |
| **x_managed_user_id** | **string**| The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |
| **x_managed_user_external_id** | **string**| Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | [optional] |

### Return type

[**\WidgeticApi\Model\UpdateTranslationStatusAnswerResponse**](../Model/UpdateTranslationStatusAnswerResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

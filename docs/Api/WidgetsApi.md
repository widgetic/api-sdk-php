# WidgeticApi\WidgetsApi

All URIs are relative to https://api.widgetic.com/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createCompositionFromWidget()**](WidgetsApi.md#createCompositionFromWidget) | **POST** /widgets/{id}/composition | Create a composition for a widget in one call |
| [**createWidget()**](WidgetsApi.md#createWidget) | **POST** /widgets | Create Widget |
| [**getWidgets()**](WidgetsApi.md#getWidgets) | **GET** /widgets | List Widgets |
| [**getWidgetsBatch()**](WidgetsApi.md#getWidgetsBatch) | **POST** /widgets/batch | Get Widgets Batch |
| [**removeWidgetManagedUser()**](WidgetsApi.md#removeWidgetManagedUser) | **DELETE** /widgets/{id}/managed-user | Take a Widget&#39;s Managed User Label Off |
| [**setWidgetManagedUser()**](WidgetsApi.md#setWidgetManagedUser) | **PUT** /widgets/{id}/managed-user | Move a Widget to Another Managed User |


## `createCompositionFromWidget()`

```php
createCompositionFromWidget($id, $idempotency_key, $create_composition_from_widget_request): \WidgeticApi\Model\CompositionResponse
```

Create a composition for a widget in one call

After a managed user publishes a widget from the creator, call this with the widget id, the customer's managed user (when the widget is not already filed under one), and optional content, design, embed settings and locale. Every input is validated before a single insert; a failure never leaves a half-made composition.  When the widget is already tagged with a managed user, you may omit `managedUserId`. When you send it, it must match that tag. Only a partner has managed users, so `managedUserId` needs an active partner API key.  A widget that keeps what visitors send (a form, a vote, a rating) declares its tables in its own source (`src/lib/meta/database.json`); they are made for the composition here, in a schema of its own, as the widget was when it was last published. A widget that keeps nothing leaves the composition without tables. If the tables cannot be made just now, or the widget's file cannot be used, the composition is still created (`201`) and `meta.warnings` says why; the tables are made the next time the widget is generated.  The widget must be published. The `Idempotency-Key` header is required.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\WidgetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | The widget id
$idempotency_key = 9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d; // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
$create_composition_from_widget_request = {"name":"Published widget embed","managedUserId":"123e4567-e89b-12d3-a456-426614174000","locale":"de-DE"}; // \WidgeticApi\Model\CreateCompositionFromWidgetRequest

try {
    $result = $apiInstance->createCompositionFromWidget($id, $idempotency_key, $create_composition_from_widget_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WidgetsApi->createCompositionFromWidget: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| The widget id | |
| **idempotency_key** | **string**| Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | |
| **create_composition_from_widget_request** | [**\WidgeticApi\Model\CreateCompositionFromWidgetRequest**](../Model/CreateCompositionFromWidgetRequest.md)|  | |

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

## `createWidget()`

```php
createWidget($idempotency_key, $new_widget): \WidgeticApi\Model\CreateWidget201Response
```

Create Widget

Creates a widget for your account: a named record with a type and some starting content, on a canvas of its own (or on an empty canvas of yours that you name: a canvas holds one widget, and one that already has a widget is refused with 409 and `CANVAS_ALREADY_HAS_WIDGET`). It costs no credits and has no code yet; the code is generated for it afterwards. The new widget is yours, and you can list it with `getWidgets`. A widget is a draft until you say otherwise (`isDraft: false`).  If a step after the widget was saved does not go through, the widget is still created, and `data.warnings` says what did not. Read it before relying on the widget.  A widget can be placed on one of your canvases (`canvasId`), in a project you can edit (`projectId`) or in a workspace where you may create widgets (`organizationId`). Naming anything you cannot use is refused with 403, and the answer is the same whether it exists or not. Leave `projectId` out and a key or a connection that reaches exactly one project files the widget in that project.  Every widget belongs to one workspace. It goes where its project is; with no project, in the workspace you name (`organizationId`); and when you name neither, in the workspace the call works in (the one your API key or connection belongs to, or the one you last chose on widgetic.com). A project of one workspace together with the id of another is refused with 400. A person who belongs to no workspace yet is told so (403 `NO_WORKSPACE`), and a call that acts for no person (an internal service) must name the workspace.  To make the widget for one of your managed users, send `managedUserId` or `managedUserExternalId`. Only a partner has managed users, so this needs an active partner API key. The widget stays in your account and is yours to edit; the tag lets you list one user's widgets with `getWidgets`. The managed user must be yours and active: one that is not yours, or does not exist, is answered with 404 and `MANAGED_USER_NOT_FOUND`, and one that is switched off with 409 and `MANAGED_USER_INACTIVE`. The tag is set here and does not change afterwards.  This call has a limit of its own: 120 per minute for each account (ask Widgetic if you need more). Past that the call is answered with 429 and a `Retry-After`. A widget has no database of its own: what the visitors of a composition leave is kept in the tables of that composition, made when the composition is. The `Idempotency-Key` header is required; send the same key when you retry, so one widget is created, not two.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\WidgetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$idempotency_key = 'idempotency_key_example'; // string | A unique value (a UUID is fine) that makes a retry of this request safe.
$new_widget = new \WidgeticApi\Model\NewWidget(); // \WidgeticApi\Model\NewWidget

try {
    $result = $apiInstance->createWidget($idempotency_key, $new_widget);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WidgetsApi->createWidget: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotency_key** | **string**| A unique value (a UUID is fine) that makes a retry of this request safe. | |
| **new_widget** | [**\WidgeticApi\Model\NewWidget**](../Model/NewWidget.md)|  | |

### Return type

[**\WidgeticApi\Model\CreateWidget201Response**](../Model/CreateWidget201Response.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getWidgets()`

```php
getWidgets($page, $size, $canvas_id, $managed_user_id, $managed_user_external_id): \WidgeticApi\Model\GetWidgets200Response
```

List Widgets

Lists the widgets your account owns, newest first. A widget is the reusable piece a composition is made from; this is your own library, not a catalogue of Widgetic's widgets.  Pass `page` (counting from 1) and `size` (1 to 100, 20 when left out) to read the list one page at a time. `meta` then carries `total`, `hasNextPage` and `hasPreviousPage`, so a client can walk the list to its end. A page past the end is an empty list. Without `page` and `size` the call returns the whole list in one response, which only suits an account with a few widgets.  Pass `canvasId` to find the widget on one of your canvases. A canvas holds one widget, so that list has one widget, or none while the canvas is empty. It is always returned whole, whatever `page` and `size` say.  Pass `managedUserId` (Widgetic's id for one of your managed users) or `managedUserExternalId` (your own identifier for the user) to list only the widgets made for that managed user. Only a partner has managed users, so this needs an active partner API key. The widgets of your other managed users, and your own, are left out. It combines with `page`, `size` and `canvasId`. A managed user that is not yours, or does not exist, is answered with 404 and `MANAGED_USER_NOT_FOUND`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\WidgetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 56; // int | Page to return, counting from 1. Giving `page` or `size` turns paging on.
$size = 56; // int | How many widgets a page holds (20 when `page` is given without it). Giving `page` or `size` turns paging on.
$canvas_id = 'canvas_id_example'; // string | Find the widget on this canvas. A canvas holds one widget, so the list has one widget, or none while the canvas is empty. The list is returned whole.
$managed_user_id = 'managed_user_id_example'; // string | List only the widgets made for this managed user (Widgetic's id for the user). Partners only, with an active partner API key. Send this or `managedUserExternalId`, not both.
$managed_user_external_id = 'managed_user_external_id_example'; // string | List only the widgets made for the managed user you registered with this `externalId` (your own identifier for the user). Partners only. Send this or `managedUserId`, not both.

try {
    $result = $apiInstance->getWidgets($page, $size, $canvas_id, $managed_user_id, $managed_user_external_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WidgetsApi->getWidgets: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Page to return, counting from 1. Giving &#x60;page&#x60; or &#x60;size&#x60; turns paging on. | [optional] |
| **size** | **int**| How many widgets a page holds (20 when &#x60;page&#x60; is given without it). Giving &#x60;page&#x60; or &#x60;size&#x60; turns paging on. | [optional] |
| **canvas_id** | **string**| Find the widget on this canvas. A canvas holds one widget, so the list has one widget, or none while the canvas is empty. The list is returned whole. | [optional] |
| **managed_user_id** | **string**| List only the widgets made for this managed user (Widgetic&#39;s id for the user). Partners only, with an active partner API key. Send this or &#x60;managedUserExternalId&#x60;, not both. | [optional] |
| **managed_user_external_id** | **string**| List only the widgets made for the managed user you registered with this &#x60;externalId&#x60; (your own identifier for the user). Partners only. Send this or &#x60;managedUserId&#x60;, not both. | [optional] |

### Return type

[**\WidgeticApi\Model\GetWidgets200Response**](../Model/GetWidgets200Response.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getWidgetsBatch()`

```php
getWidgetsBatch($get_widgets_batch_request): \WidgeticApi\Model\GetWidgetsBatchResponse
```

Get Widgets Batch

Retrieves multiple widgets by their IDs in a single request. An id that is not found, or that is not yours, is reported in `errors` exactly like one that does not exist. Called with an editor session, only the widgets made for the session's managed user are returned.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\WidgetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$get_widgets_batch_request = new \WidgeticApi\Model\GetWidgetsBatchRequest(); // \WidgeticApi\Model\GetWidgetsBatchRequest

try {
    $result = $apiInstance->getWidgetsBatch($get_widgets_batch_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WidgetsApi->getWidgetsBatch: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **get_widgets_batch_request** | [**\WidgeticApi\Model\GetWidgetsBatchRequest**](../Model/GetWidgetsBatchRequest.md)|  | |

### Return type

[**\WidgeticApi\Model\GetWidgetsBatchResponse**](../Model/GetWidgetsBatchResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `removeWidgetManagedUser()`

```php
removeWidgetManagedUser($id): \WidgeticApi\Model\ManagedUserLabelResponse
```

Take a Widget's Managed User Label Off

Takes a widget off the managed user it is filed under, so it is your own again. Its canvas comes off the managed user with it. The compositions made from the widget keep the managed user each one is filed under. A widget that is filed under no one answers the same, so a retry is safe.  Only the account that made the widget can do this (`404` for any other), and only with your own API key: a call made for one managed user (an editor session, or the `X-Managed-User-Id` header) is refused with `403`. The API key needs the `partner:write` and `content:write` scopes.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\WidgetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Widget ID

try {
    $result = $apiInstance->removeWidgetManagedUser($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WidgetsApi->removeWidgetManagedUser: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Widget ID | |

### Return type

[**\WidgeticApi\Model\ManagedUserLabelResponse**](../Model/ManagedUserLabelResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setWidgetManagedUser()`

```php
setWidgetManagedUser($id, $managed_user_reference): \WidgeticApi\Model\ManagedUserLabelResponse
```

Move a Widget to Another Managed User

Files a widget you made under a managed user, or moves it to another one, after it was created. Name the managed user by Widgetic's id (`managedUserId`) or by your own identifier for the user (`managedUserExternalId`), never both. It must be one of your managed users, and switched on (`409 MANAGED_USER_INACTIVE` otherwise).  The widget's canvas moves with it, because a widget made without a canvas of its own gets one filed under the same managed user. The compositions made from the widget do not move: each keeps the managed user it is filed under, so a widget can stay shared by compositions of several of your customers. Nothing else about the widget changes. Reports read who something is filed under when they are asked for, so the widget counts for its new managed user from then on. Sending the managed user it already has is not an error.  Only the account that made the widget can do this (`404` for any other), and only with your own API key: a call made for one managed user (an editor session, or the `X-Managed-User-Id` header) is refused with `403`. The API key needs the `partner:write` and `content:write` scopes.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\WidgetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Widget ID
$managed_user_reference = new \WidgeticApi\Model\ManagedUserReference(); // \WidgeticApi\Model\ManagedUserReference

try {
    $result = $apiInstance->setWidgetManagedUser($id, $managed_user_reference);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WidgetsApi->setWidgetManagedUser: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Widget ID | |
| **managed_user_reference** | [**\WidgeticApi\Model\ManagedUserReference**](../Model/ManagedUserReference.md)|  | |

### Return type

[**\WidgeticApi\Model\ManagedUserLabelResponse**](../Model/ManagedUserLabelResponse.md)

### Authorization

[apiKeyAuth](../../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

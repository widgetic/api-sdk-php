# WidgeticApi\OrganizationsApi

All URIs are relative to https://api.widgetic.com/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**addOrganizationDomain()**](OrganizationsApi.md#addOrganizationDomain) | **POST** /organizations/{orgId}/domains | Add Organization Allowed Domain |
| [**deleteOrganizationDomain()**](OrganizationsApi.md#deleteOrganizationDomain) | **DELETE** /organizations/{orgId}/domains/{domainId} | Delete Organization Allowed Domain |
| [**getOrganizationDomains()**](OrganizationsApi.md#getOrganizationDomains) | **GET** /organizations/{orgId}/domains | Get Organization Allowed Domains |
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

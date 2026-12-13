# OpenAPIClient-php

API documentation for the Widgetic API Gateway


## Installation & Usage

### Requirements

PHP 7.4 and later.
Should also work with PHP 8.0.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/widgetic/api-sdk-php.git"
    }
  ],
  "require": {
    "widgetic/api-sdk-php": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/OpenAPIClient-php/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure Bearer (JWT) authorization: apiKeyAuth
$config = WidgeticApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new WidgeticApi\Api\ABTestingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 789e0123-e89b-12d3-a456-426614174002; // string | The id of the workspace (its organization UUID)
$test_id = 123e4567-e89b-12d3-a456-426614174000; // string | AB test ID
$x_managed_user_id = 3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90; // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.
$x_managed_user_external_id = customer-1042; // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user.

try {
    $result = $apiInstance->checkWorkspaceABTestAutoStop($workspace_id, $test_id, $x_managed_user_id, $x_managed_user_external_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ABTestingApi->checkWorkspaceABTestAutoStop: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to *https://api.widgetic.com/v1*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*ABTestingApi* | [**checkWorkspaceABTestAutoStop**](docs/Api/ABTestingApi.md#checkworkspaceabtestautostop) | **GET** /workspaces/{workspaceId}/ab-tests/{testId}/auto-stop-check | Check Auto-Stop Status in Workspace
*ABTestingApi* | [**createWorkspaceABTest**](docs/Api/ABTestingApi.md#createworkspaceabtest) | **POST** /workspaces/{workspaceId}/ab-tests | Create AB Test in Workspace
*ABTestingApi* | [**deleteWorkspaceABTest**](docs/Api/ABTestingApi.md#deleteworkspaceabtest) | **DELETE** /workspaces/{workspaceId}/ab-tests/{testId} | Delete AB Test from Workspace
*ABTestingApi* | [**getAvailableMetrics**](docs/Api/ABTestingApi.md#getavailablemetrics) | **GET** /metrics/available | Get Available Success Metrics
*ABTestingApi* | [**getCompositionABGoalTargets**](docs/Api/ABTestingApi.md#getcompositionabgoaltargets) | **GET** /workspaces/{workspaceId}/compositions/{id}/ab-goal-targets | List the Elements of a Composition That Can Be an A/B Test Goal
*ABTestingApi* | [**getWorkspaceABTest**](docs/Api/ABTestingApi.md#getworkspaceabtest) | **GET** /workspaces/{workspaceId}/ab-tests/{testId} | Get AB Test from Workspace
*ABTestingApi* | [**getWorkspaceABTestDiagnosis**](docs/Api/ABTestingApi.md#getworkspaceabtestdiagnosis) | **GET** /workspaces/{workspaceId}/ab-tests/{testId}/diagnosis | Get AB Test AI Review from Workspace
*ABTestingApi* | [**getWorkspaceABTestStatistics**](docs/Api/ABTestingApi.md#getworkspaceabteststatistics) | **GET** /workspaces/{workspaceId}/ab-tests/{testId}/statistics | Get AB Test Statistics from Workspace
*ABTestingApi* | [**listWorkspaceABTests**](docs/Api/ABTestingApi.md#listworkspaceabtests) | **GET** /workspaces/{workspaceId}/ab-tests | List AB Tests in Workspace
*ABTestingApi* | [**pauseWorkspaceABTest**](docs/Api/ABTestingApi.md#pauseworkspaceabtest) | **POST** /workspaces/{workspaceId}/ab-tests/{testId}/pause | Pause AB Test in Workspace
*ABTestingApi* | [**setWorkspaceABTestDuration**](docs/Api/ABTestingApi.md#setworkspaceabtestduration) | **PUT** /workspaces/{workspaceId}/ab-tests/{testId}/duration | Set AB Test Duration in Workspace
*ABTestingApi* | [**startWorkspaceABTest**](docs/Api/ABTestingApi.md#startworkspaceabtest) | **POST** /workspaces/{workspaceId}/ab-tests/{testId}/start | Start AB Test in Workspace
*ABTestingApi* | [**stopWorkspaceABTest**](docs/Api/ABTestingApi.md#stopworkspaceabtest) | **POST** /workspaces/{workspaceId}/ab-tests/{testId}/stop | Stop AB Test in Workspace
*ABTestingApi* | [**updateWorkspaceABTest**](docs/Api/ABTestingApi.md#updateworkspaceabtest) | **PUT** /workspaces/{workspaceId}/ab-tests/{testId} | Update AB Test in Workspace
*ABTestingApi* | [**validateWorkspaceGoalTracking**](docs/Api/ABTestingApi.md#validateworkspacegoaltracking) | **POST** /workspaces/{workspaceId}/ab-tests/validate-goal-tracking | Validate Goal Tracking in Workspace
*BrandKitApi* | [**deleteBrandKit**](docs/Api/BrandKitApi.md#deletebrandkit) | **DELETE** /brand-kit | Reset the Brand Kit to the default
*BrandKitApi* | [**deleteBrandKitAsset**](docs/Api/BrandKitApi.md#deletebrandkitasset) | **DELETE** /brand-kit/assets/{assetId} | Remove a font or icon from the Brand Kit
*BrandKitApi* | [**getBrandKit**](docs/Api/BrandKitApi.md#getbrandkit) | **GET** /brand-kit | The Brand Kit of the current workspace
*BrandKitApi* | [**patchBrandKit**](docs/Api/BrandKitApi.md#patchbrandkit) | **PATCH** /brand-kit | Change part of the Brand Kit
*BrandKitApi* | [**patchBrandKitAsset**](docs/Api/BrandKitApi.md#patchbrandkitasset) | **PATCH** /brand-kit/assets/{assetId} | Rename an icon or relabel a font variant
*BrandKitApi* | [**postBrandKitFont**](docs/Api/BrandKitApi.md#postbrandkitfont) | **POST** /brand-kit/fonts | Upload a font file to the Brand Kit
*BrandKitApi* | [**postBrandKitIcon**](docs/Api/BrandKitApi.md#postbrandkiticon) | **POST** /brand-kit/icons | Add a named SVG icon to the Brand Kit
*BrandKitApi* | [**putBrandKit**](docs/Api/BrandKitApi.md#putbrandkit) | **PUT** /brand-kit | Save Brand Kit tokens
*CanvasesApi* | [**createCanvas**](docs/Api/CanvasesApi.md#createcanvas) | **POST** /canvases | Create Canvas
*CanvasesApi* | [**deleteCanvas**](docs/Api/CanvasesApi.md#deletecanvas) | **DELETE** /canvases/{id} | Delete Canvas
*CanvasesApi* | [**getAllCanvases**](docs/Api/CanvasesApi.md#getallcanvases) | **GET** /canvases | Get All Canvases
*CanvasesApi* | [**getCanvas**](docs/Api/CanvasesApi.md#getcanvas) | **GET** /canvases/{id} | Get Canvas
*CanvasesApi* | [**updateCanvas**](docs/Api/CanvasesApi.md#updatecanvas) | **PUT** /canvases/{id} | Update Canvas
*CompositionsApi* | [**addAiAnswersKnowledgeDocument**](docs/Api/CompositionsApi.md#addaianswersknowledgedocument) | **POST** /compositions/{id}/adapters/ai-answers/knowledge/documents | Add a document for a widget&#39;s AI to answer from
*CompositionsApi* | [**addAiAnswersKnowledgeFile**](docs/Api/CompositionsApi.md#addaianswersknowledgefile) | **POST** /compositions/{id}/adapters/ai-answers/knowledge/documents/file | Add a text file or a picture of a document (a PDF once PDFs are read) for a widget&#39;s AI to answer from
*CompositionsApi* | [**checkCompositionAccess**](docs/Api/CompositionsApi.md#checkcompositionaccess) | **GET** /compositions/{id}/access | Check Composition Access
*CompositionsApi* | [**createComposition**](docs/Api/CompositionsApi.md#createcomposition) | **POST** /compositions | Create Composition
*CompositionsApi* | [**createCompositionContentItem**](docs/Api/CompositionsApi.md#createcompositioncontentitem) | **POST** /compositions/{id}/content/{list}/items | Add a content list item
*CompositionsApi* | [**createCompositionDatabaseRecord**](docs/Api/CompositionsApi.md#createcompositiondatabaserecord) | **POST** /compositions/{id}/database/{table} | Create Record In Composition Database
*CompositionsApi* | [**deleteComposition**](docs/Api/CompositionsApi.md#deletecomposition) | **DELETE** /compositions/{id} | Delete Composition
*CompositionsApi* | [**deleteCompositionContentItem**](docs/Api/CompositionsApi.md#deletecompositioncontentitem) | **DELETE** /compositions/{id}/content/{list}/items/{itemId} | Delete a content list item
*CompositionsApi* | [**deleteCompositionDataSource**](docs/Api/CompositionsApi.md#deletecompositiondatasource) | **DELETE** /compositions/{id}/data-source | Remove the composition data source binding
*CompositionsApi* | [**deleteCompositionDatabaseRecord**](docs/Api/CompositionsApi.md#deletecompositiondatabaserecord) | **DELETE** /compositions/{id}/database/{table}/{recordId} | Delete Record From Composition Database
*CompositionsApi* | [**deleteCompositionEntryItems**](docs/Api/CompositionsApi.md#deletecompositionentryitems) | **DELETE** /compositions/{id}/entries/{table}/items | Delete composition entry items by id or host context
*CompositionsApi* | [**describeCompositionEntries**](docs/Api/CompositionsApi.md#describecompositionentries) | **GET** /compositions/{id}/entries | Describe What a Composition Keeps
*CompositionsApi* | [**duplicateComposition**](docs/Api/CompositionsApi.md#duplicatecomposition) | **POST** /compositions/{id}/duplicate | Duplicate Composition
*CompositionsApi* | [**exportCompositionEntryItems**](docs/Api/CompositionsApi.md#exportcompositionentryitems) | **GET** /compositions/{id}/entries/{table}/export | Export composition entry items
*CompositionsApi* | [**getAiAnswersKnowledge**](docs/Api/CompositionsApi.md#getaianswersknowledge) | **GET** /compositions/{id}/adapters/ai-answers/knowledge | See the documents a widget&#39;s AI answers from
*CompositionsApi* | [**getAllCompositions**](docs/Api/CompositionsApi.md#getallcompositions) | **GET** /compositions | Get All Compositions
*CompositionsApi* | [**getCompositionById**](docs/Api/CompositionsApi.md#getcompositionbyid) | **GET** /compositions/{id} | Get Composition
*CompositionsApi* | [**getCompositionContent**](docs/Api/CompositionsApi.md#getcompositioncontent) | **GET** /compositions/{id}/content | Get Current Content
*CompositionsApi* | [**getCompositionContentSchema**](docs/Api/CompositionsApi.md#getcompositioncontentschema) | **GET** /compositions/{id}/schema/content | Get Content Schema
*CompositionsApi* | [**getCompositionDataSource**](docs/Api/CompositionsApi.md#getcompositiondatasource) | **GET** /compositions/{id}/data-source | Read the composition data source binding
*CompositionsApi* | [**getCompositionDatabaseRecord**](docs/Api/CompositionsApi.md#getcompositiondatabaserecord) | **GET** /compositions/{id}/database/{table}/{recordId} | Get Record From Composition Database
*CompositionsApi* | [**getCompositionDatabaseRecords**](docs/Api/CompositionsApi.md#getcompositiondatabaserecords) | **GET** /compositions/{id}/database/{table} | Get All Records From Composition Database Table
*CompositionsApi* | [**getCompositionDesign**](docs/Api/CompositionsApi.md#getcompositiondesign) | **GET** /compositions/{id}/design | Get Composition Design
*CompositionsApi* | [**getCompositionDesignSchema**](docs/Api/CompositionsApi.md#getcompositiondesignschema) | **GET** /compositions/{id}/schema/design | Get Design Schema
*CompositionsApi* | [**getCompositionEmbedSchema**](docs/Api/CompositionsApi.md#getcompositionembedschema) | **GET** /compositions/{id}/schema/embed | Get Embed Schema
*CompositionsApi* | [**getCompositionEmbedSettings**](docs/Api/CompositionsApi.md#getcompositionembedsettings) | **GET** /compositions/{id}/embed-settings | Get Composition Embed Settings
*CompositionsApi* | [**getCompositionPreview**](docs/Api/CompositionsApi.md#getcompositionpreview) | **GET** /compositions/{id}/preview | Get Composition Preview
*CompositionsApi* | [**getCompositionVersions**](docs/Api/CompositionsApi.md#getcompositionversions) | **GET** /compositions/{id}/versions | Get Composition Versions
*CompositionsApi* | [**getCompositionsBatch**](docs/Api/CompositionsApi.md#getcompositionsbatch) | **POST** /compositions/batch | Get Compositions Batch
*CompositionsApi* | [**listCompositionEntryItems**](docs/Api/CompositionsApi.md#listcompositionentryitems) | **GET** /compositions/{id}/entries/{table}/items | List composition entry items with paging and filters
*CompositionsApi* | [**patchCompositionContentItem**](docs/Api/CompositionsApi.md#patchcompositioncontentitem) | **PATCH** /compositions/{id}/content/{list}/items/{itemId} | Update a content list item
*CompositionsApi* | [**readCompositionEntries**](docs/Api/CompositionsApi.md#readcompositionentries) | **GET** /compositions/{id}/entries/{table} | Read the Entries of a Composition&#39;s Table
*CompositionsApi* | [**removeAiAnswersKnowledgeDocument**](docs/Api/CompositionsApi.md#removeaianswersknowledgedocument) | **DELETE** /compositions/{id}/adapters/ai-answers/knowledge/documents/{documentId} | Remove a document from a widget&#39;s knowledge base
*CompositionsApi* | [**removeCompositionManagedUser**](docs/Api/CompositionsApi.md#removecompositionmanageduser) | **DELETE** /compositions/{id}/managed-user | Take a Composition&#39;s Managed User Label Off
*CompositionsApi* | [**setCompositionDataSource**](docs/Api/CompositionsApi.md#setcompositiondatasource) | **PUT** /compositions/{id}/data-source | Bind a public JSON data source for embed refresh
*CompositionsApi* | [**setCompositionManagedUser**](docs/Api/CompositionsApi.md#setcompositionmanageduser) | **PUT** /compositions/{id}/managed-user | Move a Composition to Another Managed User
*CompositionsApi* | [**setDynamicContent**](docs/Api/CompositionsApi.md#setdynamiccontent) | **PUT** /compositions/{id}/content | Set Dynamic Content
*CompositionsApi* | [**updateComposition**](docs/Api/CompositionsApi.md#updatecomposition) | **PUT** /compositions/{id} | Update Composition
*CompositionsApi* | [**updateCompositionDatabaseRecord**](docs/Api/CompositionsApi.md#updatecompositiondatabaserecord) | **PUT** /compositions/{id}/database/{table}/{recordId} | Update Record In Composition Database
*CompositionsApi* | [**updateCompositionStatus**](docs/Api/CompositionsApi.md#updatecompositionstatus) | **PUT** /compositions/{id}/status | Update Composition Status
*CompositionsApi* | [**validateCompositionContent**](docs/Api/CompositionsApi.md#validatecompositioncontent) | **POST** /compositions/{id}/content/validate | Validate Content
*CreditsApi* | [**getUserCreditBalance**](docs/Api/CreditsApi.md#getusercreditbalance) | **GET** /credits/user/{userId}/balance | Get an account&#39;s credit balance
*CreditsApi* | [**getUserCreditTransactions**](docs/Api/CreditsApi.md#getusercredittransactions) | **GET** /credits/user/{userId}/transactions | List an account&#39;s credit ledger
*EntitlementsApi* | [**getManagedUserEntitlements**](docs/Api/EntitlementsApi.md#getmanageduserentitlements) | **GET** /entitlements/managed-users/{managedUserId} | Get managed user entitlements
*EntitlementsApi* | [**getPartnerEntitlements**](docs/Api/EntitlementsApi.md#getpartnerentitlements) | **GET** /entitlements/partners/{partnerId} | Get partner entitlements
*InvoicesApi* | [**getInvoicesByPartnerId**](docs/Api/InvoicesApi.md#getinvoicesbypartnerid) | **GET** /invoices/partner/{partnerId} | List a partner&#39;s invoices
*ManagedUsersApi* | [**copyPresetForManagedUser**](docs/Api/ManagedUsersApi.md#copypresetformanageduser) | **POST** /managed-users/{id}/presets/{key}/copy | Give a managed user a copy of one of your presets
*ManagedUsersApi* | [**createCompositionFromPreset**](docs/Api/ManagedUsersApi.md#createcompositionfrompreset) | **POST** /managed-users/{id}/presets/{key}/composition | Create a composition from one of your presets in one call
*ManagedUsersApi* | [**createManagedUser**](docs/Api/ManagedUsersApi.md#createmanageduser) | **POST** /managed-users | Create Managed User
*ManagedUsersApi* | [**createManagedUserEditorSession**](docs/Api/ManagedUsersApi.md#createmanagedusereditorsession) | **POST** /managed-users/{id}/editor-sessions | Create an editor session for a managed user
*ManagedUsersApi* | [**deleteManagedUser**](docs/Api/ManagedUsersApi.md#deletemanageduser) | **DELETE** /managed-users/{id} | Delete Managed User
*ManagedUsersApi* | [**getAllManagedUsers**](docs/Api/ManagedUsersApi.md#getallmanagedusers) | **GET** /managed-users | Get Managed Users
*ManagedUsersApi* | [**getManagedUserById**](docs/Api/ManagedUsersApi.md#getmanageduserbyid) | **GET** /managed-users/{id} | Get Managed User By ID
*ManagedUsersApi* | [**getManagedUserDesignDefaults**](docs/Api/ManagedUsersApi.md#getmanageduserdesigndefaults) | **GET** /managed-users/{id}/design-defaults | Read design defaults for one managed user
*ManagedUsersApi* | [**getManagedUserLimits**](docs/Api/ManagedUsersApi.md#getmanageduserlimits) | **GET** /managed-users/{id}/limits | Read monthly credit cap and usage for one managed user
*ManagedUsersApi* | [**getManagedUserStorageUsage**](docs/Api/ManagedUsersApi.md#getmanageduserstorageusage) | **GET** /managed-users/{id}/storage-usage | Storage used by one managed user&#39;s uploads
*ManagedUsersApi* | [**getManagedUserUsage**](docs/Api/ManagedUsersApi.md#getmanageduserusage) | **GET** /managed-users/{id}/usage | What a managed user&#39;s editor sessions spent
*ManagedUsersApi* | [**getManagedUsersByManagerId**](docs/Api/ManagedUsersApi.md#getmanagedusersbymanagerid) | **GET** /users/{managerId}/managed-users | Get Managed Users By Manager
*ManagedUsersApi* | [**listManagedUserEntries**](docs/Api/ManagedUsersApi.md#listmanageduserentries) | **GET** /managed-users/{id}/entries | List entries across a managed user&#39;s compositions
*ManagedUsersApi* | [**revokeManagedUserEditorSession**](docs/Api/ManagedUsersApi.md#revokemanagedusereditorsession) | **DELETE** /managed-users/{id}/editor-sessions/{sessionId} | End one editor session of a managed user
*ManagedUsersApi* | [**revokeManagedUserEditorSessions**](docs/Api/ManagedUsersApi.md#revokemanagedusereditorsessions) | **DELETE** /managed-users/{id}/editor-sessions | End every editor session of a managed user
*ManagedUsersApi* | [**setManagedUserDesignDefaults**](docs/Api/ManagedUsersApi.md#setmanageduserdesigndefaults) | **PUT** /managed-users/{id}/design-defaults | Set or clear design defaults for one managed user
*ManagedUsersApi* | [**setManagedUserLimits**](docs/Api/ManagedUsersApi.md#setmanageduserlimits) | **PUT** /managed-users/{id}/limits | Set or clear the monthly credit cap for one managed user
*ManagedUsersApi* | [**updateManagedUser**](docs/Api/ManagedUsersApi.md#updatemanageduser) | **PUT** /managed-users/{id} | Update Managed User
*OperationsApi* | [**getOperation**](docs/Api/OperationsApi.md#getoperation) | **GET** /operations/{id} | Get operation status
*OrganizationsApi* | [**addOrganizationDomain**](docs/Api/OrganizationsApi.md#addorganizationdomain) | **POST** /organizations/{orgId}/domains | Add Organization Allowed Domain
*OrganizationsApi* | [**createOrganizationApiKey**](docs/Api/OrganizationsApi.md#createorganizationapikey) | **POST** /organizations/{orgId}/api-keys | Create Organization API Key
*OrganizationsApi* | [**createOrganizationTranslation**](docs/Api/OrganizationsApi.md#createorganizationtranslation) | **POST** /organizations/{orgId}/translations | Create Organization Translation
*OrganizationsApi* | [**deleteOrganizationApiKey**](docs/Api/OrganizationsApi.md#deleteorganizationapikey) | **DELETE** /organizations/{orgId}/api-keys/{keyId} | Delete Organization API Key
*OrganizationsApi* | [**deleteOrganizationDomain**](docs/Api/OrganizationsApi.md#deleteorganizationdomain) | **DELETE** /organizations/{orgId}/domains/{domainId} | Delete Organization Allowed Domain
*OrganizationsApi* | [**getOrganizationApiKeyUsageLogs**](docs/Api/OrganizationsApi.md#getorganizationapikeyusagelogs) | **GET** /organizations/{orgId}/api-keys/{keyId}/logs | Get Organization API Key Usage Logs
*OrganizationsApi* | [**getOrganizationApiKeys**](docs/Api/OrganizationsApi.md#getorganizationapikeys) | **GET** /organizations/{orgId}/api-keys | Get Organization API Keys
*OrganizationsApi* | [**getOrganizationDomains**](docs/Api/OrganizationsApi.md#getorganizationdomains) | **GET** /organizations/{orgId}/domains | Get Organization Allowed Domains
*OrganizationsApi* | [**listOrganizationTranslations**](docs/Api/OrganizationsApi.md#listorganizationtranslations) | **GET** /organizations/{orgId}/translations | List Organization Translations
*OrganizationsApi* | [**updateOrganizationApiKey**](docs/Api/OrganizationsApi.md#updateorganizationapikey) | **PUT** /organizations/{orgId}/api-keys/{keyId} | Update Organization API Key
*OrganizationsApi* | [**updateOrganizationDomain**](docs/Api/OrganizationsApi.md#updateorganizationdomain) | **PUT** /organizations/{orgId}/domains/{domainId} | Update Organization Allowed Domain
*PartnersApi* | [**addPartnerDemoContent**](docs/Api/PartnersApi.md#addpartnerdemocontent) | **POST** /partners/{partnerId}/demo-content | Add a file to the demo content of a partner
*PartnersApi* | [**confirmPartnerAdapterConnection**](docs/Api/PartnersApi.md#confirmpartneradapterconnection) | **POST** /partners/{partnerId}/adapter-connections/{adapterId}/{credentialKey}/confirm | Confirm a partner&#39;s adapter address with the code that was emailed to it
*PartnersApi* | [**createPartnerExtraCreditsInvoice**](docs/Api/PartnersApi.md#createpartnerextracreditsinvoice) | **POST** /partners/{partnerId}/credits/extra-invoice | Buy extra credits for a partner
*PartnersApi* | [**getMyPartners**](docs/Api/PartnersApi.md#getmypartners) | **GET** /partners/mine | Find the partner you administer
*PartnersApi* | [**getPartnerAdapterConnections**](docs/Api/PartnersApi.md#getpartneradapterconnections) | **GET** /partners/{partnerId}/adapter-connections | See which adapter keys a partner has connected
*PartnersApi* | [**getPartnerAnalyticsByManagedUser**](docs/Api/PartnersApi.md#getpartneranalyticsbymanageduser) | **GET** /partners/{partnerId}/analytics/managed-users | What each managed user&#39;s widgets did
*PartnersApi* | [**getPartnerAnalyticsSummary**](docs/Api/PartnersApi.md#getpartneranalyticssummary) | **GET** /partners/{partnerId}/analytics/summary | What was done with a partner&#39;s published widgets
*PartnersApi* | [**getPartnerAnalyticsTimeline**](docs/Api/PartnersApi.md#getpartneranalyticstimeline) | **GET** /partners/{partnerId}/analytics/timeline | What was done with a partner&#39;s widgets, day by day
*PartnersApi* | [**getPartnerAnalyticsTopWidgets**](docs/Api/PartnersApi.md#getpartneranalyticstopwidgets) | **GET** /partners/{partnerId}/analytics/top-widgets | Which widgets were viewed the most
*PartnersApi* | [**getPartnerBillingOverview**](docs/Api/PartnersApi.md#getpartnerbillingoverview) | **GET** /partners/{partnerId}/billing-overview | Get comprehensive partner billing overview
*PartnersApi* | [**getPartnerContract**](docs/Api/PartnersApi.md#getpartnercontract) | **GET** /partners/{partnerId}/contract | Get a partner&#39;s contract
*PartnersApi* | [**getPartnerCreditBalance**](docs/Api/PartnersApi.md#getpartnercreditbalance) | **GET** /partners/{partnerId}/credits/balance | Get partner credit balance
*PartnersApi* | [**getPartnerCreditTransactions**](docs/Api/PartnersApi.md#getpartnercredittransactions) | **GET** /partners/{partnerId}/credits/transactions | Get partner credit transaction history
*PartnersApi* | [**getPartnerDataDatabase**](docs/Api/PartnersApi.md#getpartnerdatadatabase) | **GET** /partners/{partnerId}/data-database | See the Neon database a partner keeps the data of its compositions in
*PartnersApi* | [**getPartnerDesignDefaults**](docs/Api/PartnersApi.md#getpartnerdesigndefaults) | **GET** /partners/{partnerId}/design-defaults | Read partner-wide design defaults
*PartnersApi* | [**getPartnerEntryContextSigning**](docs/Api/PartnersApi.md#getpartnerentrycontextsigning) | **GET** /partners/{partnerId}/entry-context-signing | See how the context of your embeds is signed
*PartnersApi* | [**getPartnerNotificationSettings**](docs/Api/PartnersApi.md#getpartnernotificationsettings) | **GET** /partners/{partnerId}/notifications/settings | Where your notifications go
*PartnersApi* | [**getPartnerStorageDestination**](docs/Api/PartnersApi.md#getpartnerstoragedestination) | **GET** /partners/{partnerId}/storage | Get where a partner&#39;s uploaded files are stored
*PartnersApi* | [**getPartnerStorageUsage**](docs/Api/PartnersApi.md#getpartnerstorageusage) | **GET** /partners/{partnerId}/storage/usage | What a partner&#39;s customers store
*PartnersApi* | [**listPartnerDemoContent**](docs/Api/PartnersApi.md#listpartnerdemocontent) | **GET** /partners/{partnerId}/demo-content | List the demo content a partner sets for its customers&#39; widgets
*PartnersApi* | [**listPartnerNotificationDeliveries**](docs/Api/PartnersApi.md#listpartnernotificationdeliveries) | **GET** /partners/{partnerId}/notifications/deliveries | How your notifications reached you
*PartnersApi* | [**listPartnerNotifications**](docs/Api/PartnersApi.md#listpartnernotifications) | **GET** /partners/{partnerId}/notifications | What your partner account was told
*PartnersApi* | [**listPartnerPresets**](docs/Api/PartnersApi.md#listpartnerpresets) | **GET** /partners/{partnerId}/presets | List the widgets a partner offers as presets
*PartnersApi* | [**listPartnerWorkflowPresets**](docs/Api/PartnersApi.md#listpartnerworkflowpresets) | **GET** /partners/{partnerId}/workflow-presets | List the workflows a partner offers as places to start
*PartnersApi* | [**removePartnerAdapterConnection**](docs/Api/PartnersApi.md#removepartneradapterconnection) | **DELETE** /partners/{partnerId}/adapter-connections/{adapterId}/{credentialKey} | Remove an adapter key from a partner
*PartnersApi* | [**removePartnerDataDatabase**](docs/Api/PartnersApi.md#removepartnerdatadatabase) | **DELETE** /partners/{partnerId}/data-database | Stop keeping the data of a partner&#39;s compositions in its own database
*PartnersApi* | [**removePartnerDemoContent**](docs/Api/PartnersApi.md#removepartnerdemocontent) | **DELETE** /partners/{partnerId}/demo-content/{itemId} | Remove an item from the demo content of a partner
*PartnersApi* | [**removePartnerPreset**](docs/Api/PartnersApi.md#removepartnerpreset) | **DELETE** /partners/{partnerId}/presets/{key} | Take a widget off the partner&#39;s presets
*PartnersApi* | [**removePartnerStorageDestination**](docs/Api/PartnersApi.md#removepartnerstoragedestination) | **DELETE** /partners/{partnerId}/storage | Stop storing a partner&#39;s uploaded files in its own bucket
*PartnersApi* | [**removePartnerWorkflowPreset**](docs/Api/PartnersApi.md#removepartnerworkflowpreset) | **DELETE** /partners/{partnerId}/workflow-presets/{key} | Stop offering a workflow as a place to start
*PartnersApi* | [**replayPartnerNotificationDelivery**](docs/Api/PartnersApi.md#replaypartnernotificationdelivery) | **POST** /partners/{partnerId}/notifications/deliveries/{deliveryId}/replay | Send a webhook delivery again
*PartnersApi* | [**rotatePartnerEntryContextSecret**](docs/Api/PartnersApi.md#rotatepartnerentrycontextsecret) | **POST** /partners/{partnerId}/entry-context-signing/secret | Make a secret to sign the context of your embeds
*PartnersApi* | [**rotatePartnerWebhookSecret**](docs/Api/PartnersApi.md#rotatepartnerwebhooksecret) | **POST** /partners/{partnerId}/notifications/webhook-secret | Make a new secret for your webhook
*PartnersApi* | [**sendPartnerNotificationTestEvent**](docs/Api/PartnersApi.md#sendpartnernotificationtestevent) | **POST** /partners/{partnerId}/notifications/test-event | Send a test event to your webhook
*PartnersApi* | [**setPartnerAdapterConnection**](docs/Api/PartnersApi.md#setpartneradapterconnection) | **PUT** /partners/{partnerId}/adapter-connections/{adapterId}/{credentialKey} | Connect an adapter key to a partner
*PartnersApi* | [**setPartnerDataDatabase**](docs/Api/PartnersApi.md#setpartnerdatadatabase) | **PUT** /partners/{partnerId}/data-database | Keep the data of a partner&#39;s compositions in a Neon database of its own
*PartnersApi* | [**setPartnerDesignDefaults**](docs/Api/PartnersApi.md#setpartnerdesigndefaults) | **PUT** /partners/{partnerId}/design-defaults | Set or clear partner-wide design defaults
*PartnersApi* | [**setPartnerPreset**](docs/Api/PartnersApi.md#setpartnerpreset) | **PUT** /partners/{partnerId}/presets/{key} | Make a widget a preset, or replace a preset
*PartnersApi* | [**setPartnerStorageDestination**](docs/Api/PartnersApi.md#setpartnerstoragedestination) | **PUT** /partners/{partnerId}/storage | Set where a partner&#39;s uploaded files are stored
*PartnersApi* | [**setPartnerWorkflowPreset**](docs/Api/PartnersApi.md#setpartnerworkflowpreset) | **PUT** /partners/{partnerId}/workflow-presets/{key} | Offer a workflow as a place to start, or replace what a key offers
*PartnersApi* | [**updatePartnerDemoContent**](docs/Api/PartnersApi.md#updatepartnerdemocontent) | **PATCH** /partners/{partnerId}/demo-content/{itemId} | Change an item of the demo content of a partner
*PartnersApi* | [**updatePartnerEntryContextSigning**](docs/Api/PartnersApi.md#updatepartnerentrycontextsigning) | **PUT** /partners/{partnerId}/entry-context-signing | Require a signed context, or stop requiring it
*PartnersApi* | [**updatePartnerNotificationSettings**](docs/Api/PartnersApi.md#updatepartnernotificationsettings) | **PUT** /partners/{partnerId}/notifications/settings | Choose where your notifications go
*PartnersApi* | [**verifyPartnerDataDatabase**](docs/Api/PartnersApi.md#verifypartnerdatadatabase) | **POST** /partners/{partnerId}/data-database/verify | Check that a partner&#39;s own database still works
*PartnersApi* | [**verifyPartnerStorageDestination**](docs/Api/PartnersApi.md#verifypartnerstoragedestination) | **POST** /partners/{partnerId}/storage/verify | Check that a partner&#39;s storage destination still works
*PublicEmbedApi* | [**callPublicCompositionAdapter**](docs/Api/PublicEmbedApi.md#callpubliccompositionadapter) | **POST** /embed/compositions/{compositionId}/adapters/{adapterId}/{operation} | Call a gateway operation of an adapter a published widget uses
*PublicEmbedApi* | [**createPublicCompositionEntry**](docs/Api/PublicEmbedApi.md#createpubliccompositionentry) | **POST** /embed/compositions/{compositionId}/entries/{table} | Append a visitor entry through the gateway
*PublicEmbedApi* | [**getPublicCompositionEmbed**](docs/Api/PublicEmbedApi.md#getpubliccompositionembed) | **GET** /embed/compositions/{compositionId} | Resolve a composition UUID to a published widget URL
*PublicEmbedApi* | [**getPublicCompositionIframe**](docs/Api/PublicEmbedApi.md#getpubliccompositioniframe) | **GET** /embed/compositions/{compositionId}/frame | Embed a published composition with its saved values
*PublicEmbedApi* | [**getPublicWorkflow**](docs/Api/PublicEmbedApi.md#getpublicworkflow) | **GET** /embed/workflows/{workflowId} | Read the published Workflow of an embed
*PublicEmbedApi* | [**getPublicWorkflowFrame**](docs/Api/PublicEmbedApi.md#getpublicworkflowframe) | **GET** /embed/workflows/{workflowId}/frame | Show a published Workflow in a page of its own
*PublicEmbedApi* | [**getPublicWorkflowVersion**](docs/Api/PublicEmbedApi.md#getpublicworkflowversion) | **GET** /embed/workflows/{workflowId}/versions/{versionId} | Read one published version of a Workflow
*PublicEmbedApi* | [**postPublicCompositionEmbedStatus**](docs/Api/PublicEmbedApi.md#postpubliccompositionembedstatus) | **POST** /embed/compositions/status | Batch-check whether compositions are currently served for embed
*PublicEmbedApi* | [**reportPublicWorkflowEvents**](docs/Api/PublicEmbedApi.md#reportpublicworkflowevents) | **POST** /embed/workflows/{workflowId}/events | Report what visitors did in a Workflow, as counts
*PublicEmbedApi* | [**uploadPublicCompositionAdapterFile**](docs/Api/PublicEmbedApi.md#uploadpubliccompositionadapterfile) | **PUT** /embed/compositions/{compositionId}/adapters/upload/files/{ticket} | Send the file a visitor chose through the upload adapter of a published widget
*TokensApi* | [**validateToken**](docs/Api/TokensApi.md#validatetoken) | **GET** /tokens/validate | Validate current authentication token
*TranslationsApi* | [**addLanguagesToTranslation**](docs/Api/TranslationsApi.md#addlanguagestotranslation) | **POST** /translations/{id}/languages | Add new languages to translation experiment
*TranslationsApi* | [**deleteTranslation**](docs/Api/TranslationsApi.md#deletetranslation) | **DELETE** /translations/{id} | Delete a translation experiment
*TranslationsApi* | [**getLanguagePresets**](docs/Api/TranslationsApi.md#getlanguagepresets) | **GET** /translations/language-presets | Get language presets for quick selection
*TranslationsApi* | [**getSupportedLanguages**](docs/Api/TranslationsApi.md#getsupportedlanguages) | **GET** /translations/supported-languages | Get supported languages
*TranslationsApi* | [**getTranslation**](docs/Api/TranslationsApi.md#gettranslation) | **GET** /translations/{id} | Get a specific translation experiment
*TranslationsApi* | [**getTranslationAnalytics**](docs/Api/TranslationsApi.md#gettranslationanalytics) | **GET** /translations/{id}/analytics | Get analytics for translation experiment
*TranslationsApi* | [**removeLanguageFromTranslation**](docs/Api/TranslationsApi.md#removelanguagefromtranslation) | **DELETE** /translations/{id}/languages/{languageCode} | Remove a language from translation experiment
*TranslationsApi* | [**retranslateExperiment**](docs/Api/TranslationsApi.md#retranslateexperiment) | **POST** /translations/{id}/retranslate | Retranslate language variants
*TranslationsApi* | [**updateTranslationStatus**](docs/Api/TranslationsApi.md#updatetranslationstatus) | **PUT** /translations/{id}/status | Update translation experiment status
*UploadsApi* | [**deleteUpload**](docs/Api/UploadsApi.md#deleteupload) | **DELETE** /uploads/{id} | Delete an upload
*UploadsApi* | [**getUpload**](docs/Api/UploadsApi.md#getupload) | **GET** /uploads/{id} | Get an upload by id
*UploadsApi* | [**getUploadLimits**](docs/Api/UploadsApi.md#getuploadlimits) | **GET** /uploads/limits | Upload size limits and accepted file types
*UploadsApi* | [**listUploads**](docs/Api/UploadsApi.md#listuploads) | **GET** /uploads | List the files of your projects
*UploadsApi* | [**removeUploadManagedUser**](docs/Api/UploadsApi.md#removeuploadmanageduser) | **DELETE** /uploads/{id}/managed-user | Take an upload&#39;s managed user label off
*UploadsApi* | [**setUploadManagedUser**](docs/Api/UploadsApi.md#setuploadmanageduser) | **PUT** /uploads/{id}/managed-user | Move an upload to another managed user
*UploadsApi* | [**uploadFile**](docs/Api/UploadsApi.md#uploadfile) | **POST** /uploads | Upload a file
*UsersApi* | [**confirmUserAdapterConnection**](docs/Api/UsersApi.md#confirmuseradapterconnection) | **POST** /users/{userId}/adapter-connections/{adapterId}/{credentialKey}/confirm | Confirm an adapter address with the code that was emailed to it
*UsersApi* | [**getUserAdapterConnections**](docs/Api/UsersApi.md#getuseradapterconnections) | **GET** /users/{userId}/adapter-connections | See which adapter keys an account has connected
*UsersApi* | [**removeUserAdapterConnection**](docs/Api/UsersApi.md#removeuseradapterconnection) | **DELETE** /users/{userId}/adapter-connections/{adapterId}/{credentialKey} | Remove an adapter key from an account
*UsersApi* | [**setUserAdapterConnection**](docs/Api/UsersApi.md#setuseradapterconnection) | **PUT** /users/{userId}/adapter-connections/{adapterId}/{credentialKey} | Connect an adapter key to an account
*WidgetsApi* | [**createCompositionFromWidget**](docs/Api/WidgetsApi.md#createcompositionfromwidget) | **POST** /widgets/{id}/composition | Create a composition for a widget in one call
*WidgetsApi* | [**createWidget**](docs/Api/WidgetsApi.md#createwidget) | **POST** /widgets | Create Widget
*WidgetsApi* | [**getWidgets**](docs/Api/WidgetsApi.md#getwidgets) | **GET** /widgets | List Widgets
*WidgetsApi* | [**getWidgetsBatch**](docs/Api/WidgetsApi.md#getwidgetsbatch) | **POST** /widgets/batch | Get Widgets Batch
*WidgetsApi* | [**removeWidgetManagedUser**](docs/Api/WidgetsApi.md#removewidgetmanageduser) | **DELETE** /widgets/{id}/managed-user | Take a Widget&#39;s Managed User Label Off
*WidgetsApi* | [**setWidgetManagedUser**](docs/Api/WidgetsApi.md#setwidgetmanageduser) | **PUT** /widgets/{id}/managed-user | Move a Widget to Another Managed User
*WorkflowsApi* | [**archiveWorkspaceWorkflow**](docs/Api/WorkflowsApi.md#archiveworkspaceworkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/archive | Archive a Workflow
*WorkflowsApi* | [**createWorkspaceWorkflow**](docs/Api/WorkflowsApi.md#createworkspaceworkflow) | **POST** /workspaces/{workspaceId}/workflows | Create a Workflow
*WorkflowsApi* | [**createWorkspaceWorkflowFromPreset**](docs/Api/WorkflowsApi.md#createworkspaceworkflowfrompreset) | **POST** /workspaces/{workspaceId}/workflows/from-preset | Start a Workflow from a starting point
*WorkflowsApi* | [**deleteWorkspaceWorkflow**](docs/Api/WorkflowsApi.md#deleteworkspaceworkflow) | **DELETE** /workspaces/{workspaceId}/workflows/{workflowId} | Delete a Workflow
*WorkflowsApi* | [**discardWorkspaceWorkflowChanges**](docs/Api/WorkflowsApi.md#discardworkspaceworkflowchanges) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/discard | Discard the Unpublished Changes of a Workflow
*WorkflowsApi* | [**duplicateWorkspaceWorkflow**](docs/Api/WorkflowsApi.md#duplicateworkspaceworkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/duplicate | Duplicate a Workflow
*WorkflowsApi* | [**getWorkspaceWorkflow**](docs/Api/WorkflowsApi.md#getworkspaceworkflow) | **GET** /workspaces/{workspaceId}/workflows/{workflowId} | Get a Workflow
*WorkflowsApi* | [**getWorkspaceWorkflowStats**](docs/Api/WorkflowsApi.md#getworkspaceworkflowstats) | **GET** /workspaces/{workspaceId}/workflows/{workflowId}/stats | Get what Visitors Did in a Workflow
*WorkflowsApi* | [**getWorkspaceWorkflowVersion**](docs/Api/WorkflowsApi.md#getworkspaceworkflowversion) | **GET** /workspaces/{workspaceId}/workflows/{workflowId}/versions/{versionId} | Get a Published Version of a Workflow
*WorkflowsApi* | [**listWorkspaceWorkflowCompositionOptions**](docs/Api/WorkflowsApi.md#listworkspaceworkflowcompositionoptions) | **GET** /workspaces/{workspaceId}/workflows/composition-options | List the compositions a workflow can show, and what each can do
*WorkflowsApi* | [**listWorkspaceWorkflowPresets**](docs/Api/WorkflowsApi.md#listworkspaceworkflowpresets) | **GET** /workspaces/{workspaceId}/workflows/presets | List the starting points for a new Workflow
*WorkflowsApi* | [**listWorkspaceWorkflowVersions**](docs/Api/WorkflowsApi.md#listworkspaceworkflowversions) | **GET** /workspaces/{workspaceId}/workflows/{workflowId}/versions | List the Published Versions of a Workflow
*WorkflowsApi* | [**listWorkspaceWorkflows**](docs/Api/WorkflowsApi.md#listworkspaceworkflows) | **GET** /workspaces/{workspaceId}/workflows | List the Workflows of a Workspace
*WorkflowsApi* | [**pauseWorkspaceWorkflow**](docs/Api/WorkflowsApi.md#pauseworkspaceworkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/pause | Pause a Workflow
*WorkflowsApi* | [**publishWorkspaceWorkflow**](docs/Api/WorkflowsApi.md#publishworkspaceworkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/publish | Publish the Draft of a Workflow
*WorkflowsApi* | [**removeWorkspaceWorkflowManagedUser**](docs/Api/WorkflowsApi.md#removeworkspaceworkflowmanageduser) | **DELETE** /workspaces/{workspaceId}/workflows/{workflowId}/managed-user | Take a Workflow&#39;s Managed User Label Off
*WorkflowsApi* | [**restoreWorkspaceWorkflowVersion**](docs/Api/WorkflowsApi.md#restoreworkspaceworkflowversion) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/versions/{versionId}/restore | Restore a Version of a Workflow into the Draft
*WorkflowsApi* | [**resumeWorkspaceWorkflow**](docs/Api/WorkflowsApi.md#resumeworkspaceworkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/resume | Resume a Paused Workflow
*WorkflowsApi* | [**saveWorkspaceWorkflow**](docs/Api/WorkflowsApi.md#saveworkspaceworkflow) | **PUT** /workspaces/{workspaceId}/workflows/{workflowId} | Save the Draft of a Workflow
*WorkflowsApi* | [**setWorkspaceWorkflowManagedUser**](docs/Api/WorkflowsApi.md#setworkspaceworkflowmanageduser) | **PUT** /workspaces/{workspaceId}/workflows/{workflowId}/managed-user | Move a Workflow to Another Managed User
*WorkflowsApi* | [**unarchiveWorkspaceWorkflow**](docs/Api/WorkflowsApi.md#unarchiveworkspaceworkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/unarchive | Unarchive a Workflow

## Models

- [ABTest](docs/Model/ABTest.md)
- [ABTestAnswer](docs/Model/ABTestAnswer.md)
- [ABTestAnswerResponse](docs/Model/ABTestAnswerResponse.md)
- [ABTestDiagnosis](docs/Model/ABTestDiagnosis.md)
- [ABTestListAnswer](docs/Model/ABTestListAnswer.md)
- [ABTestListAnswerMeta](docs/Model/ABTestListAnswerMeta.md)
- [ABTestListAnswerResponse](docs/Model/ABTestListAnswerResponse.md)
- [ABTestRevisionRequest](docs/Model/ABTestRevisionRequest.md)
- [ABTestStatistics](docs/Model/ABTestStatistics.md)
- [ABTestStatisticsOverall](docs/Model/ABTestStatisticsOverall.md)
- [ABTestStatisticsOverallSampleRatioMismatch](docs/Model/ABTestStatisticsOverallSampleRatioMismatch.md)
- [ABTestStatisticsRecommendation](docs/Model/ABTestStatisticsRecommendation.md)
- [ABTestStatisticsVariantsInner](docs/Model/ABTestStatisticsVariantsInner.md)
- [ABTestVariant](docs/Model/ABTestVariant.md)
- [AccountCreditBalance](docs/Model/AccountCreditBalance.md)
- [AccountCreditBalanceResponse](docs/Model/AccountCreditBalanceResponse.md)
- [AccountCreditTransaction](docs/Model/AccountCreditTransaction.md)
- [AccountCreditTransactionListResponse](docs/Model/AccountCreditTransactionListResponse.md)
- [AdapterConnection](docs/Model/AdapterConnection.md)
- [AdapterConnectionListResponse](docs/Model/AdapterConnectionListResponse.md)
- [AdapterConnectionRemoval](docs/Model/AdapterConnectionRemoval.md)
- [AdapterConnectionRemovalResponse](docs/Model/AdapterConnectionRemovalResponse.md)
- [AdapterConnectionResponse](docs/Model/AdapterConnectionResponse.md)
- [AddAiAnswersKnowledgeDocumentRequest](docs/Model/AddAiAnswersKnowledgeDocumentRequest.md)
- [AddDomainRequest](docs/Model/AddDomainRequest.md)
- [AddLanguagesToTranslationAnswer](docs/Model/AddLanguagesToTranslationAnswer.md)
- [AddLanguagesToTranslationAnswerResponse](docs/Model/AddLanguagesToTranslationAnswerResponse.md)
- [AddLanguagesToTranslationRequest](docs/Model/AddLanguagesToTranslationRequest.md)
- [AddOrganizationDomainResponse](docs/Model/AddOrganizationDomainResponse.md)
- [AddOrganizationDomainResponseData](docs/Model/AddOrganizationDomainResponseData.md)
- [AddPartnerDemoContentRequest](docs/Model/AddPartnerDemoContentRequest.md)
- [AiAnswersKnowledge](docs/Model/AiAnswersKnowledge.md)
- [AiAnswersKnowledgeDocument](docs/Model/AiAnswersKnowledgeDocument.md)
- [AiAnswersKnowledgeDocumentResponse](docs/Model/AiAnswersKnowledgeDocumentResponse.md)
- [AiAnswersKnowledgeRemoval](docs/Model/AiAnswersKnowledgeRemoval.md)
- [AiAnswersKnowledgeTotals](docs/Model/AiAnswersKnowledgeTotals.md)
- [ApiKeyScope](docs/Model/ApiKeyScope.md)
- [ApiKeyUsageLog](docs/Model/ApiKeyUsageLog.md)
- [BrandColor](docs/Model/BrandColor.md)
- [BrandFont](docs/Model/BrandFont.md)
- [BrandKitAssetView](docs/Model/BrandKitAssetView.md)
- [BrandKitFigmaSource](docs/Model/BrandKitFigmaSource.md)
- [BrandKitTokens](docs/Model/BrandKitTokens.md)
- [BrandKitTokensFonts](docs/Model/BrandKitTokensFonts.md)
- [BrandKitView](docs/Model/BrandKitView.md)
- [BrandKitViewOwner](docs/Model/BrandKitViewOwner.md)
- [BrandKitViewResponse](docs/Model/BrandKitViewResponse.md)
- [BrandSpacing](docs/Model/BrandSpacing.md)
- [BrandTextStyle](docs/Model/BrandTextStyle.md)
- [Canvas](docs/Model/Canvas.md)
- [CanvasResponse](docs/Model/CanvasResponse.md)
- [CheckCompositionAccessResponse](docs/Model/CheckCompositionAccessResponse.md)
- [CheckCompositionAccessResponseData](docs/Model/CheckCompositionAccessResponseData.md)
- [CheckWorkspaceABTestAutoStopAnswer](docs/Model/CheckWorkspaceABTestAutoStopAnswer.md)
- [CheckWorkspaceABTestAutoStopAnswerData](docs/Model/CheckWorkspaceABTestAutoStopAnswerData.md)
- [CheckWorkspaceABTestAutoStopAnswerResponse](docs/Model/CheckWorkspaceABTestAutoStopAnswerResponse.md)
- [Composition](docs/Model/Composition.md)
- [CompositionDataSource](docs/Model/CompositionDataSource.md)
- [CompositionDataSourceResponse](docs/Model/CompositionDataSourceResponse.md)
- [CompositionDatabaseRecordResponse](docs/Model/CompositionDatabaseRecordResponse.md)
- [CompositionEntriesDescription](docs/Model/CompositionEntriesDescription.md)
- [CompositionEntriesDescriptionResponse](docs/Model/CompositionEntriesDescriptionResponse.md)
- [CompositionEntriesReading](docs/Model/CompositionEntriesReading.md)
- [CompositionEntriesReadingResponse](docs/Model/CompositionEntriesReadingResponse.md)
- [CompositionEntryAggregateTally](docs/Model/CompositionEntryAggregateTally.md)
- [CompositionEntryAggregatesBlock](docs/Model/CompositionEntryAggregatesBlock.md)
- [CompositionEntryColumn](docs/Model/CompositionEntryColumn.md)
- [CompositionEntryDeleteSuccess](docs/Model/CompositionEntryDeleteSuccess.md)
- [CompositionEntryDeleteSuccessData](docs/Model/CompositionEntryDeleteSuccessData.md)
- [CompositionEntryItem](docs/Model/CompositionEntryItem.md)
- [CompositionEntryItemsMeta](docs/Model/CompositionEntryItemsMeta.md)
- [CompositionEntryItemsPageSuccess](docs/Model/CompositionEntryItemsPageSuccess.md)
- [CompositionEntryTable](docs/Model/CompositionEntryTable.md)
- [CompositionEntryTally](docs/Model/CompositionEntryTally.md)
- [CompositionResponse](docs/Model/CompositionResponse.md)
- [CompositionVersion](docs/Model/CompositionVersion.md)
- [ConfirmAdapterConnectionRequest](docs/Model/ConfirmAdapterConnectionRequest.md)
- [ContentCheckFinding](docs/Model/ContentCheckFinding.md)
- [ContentItemWriteResult](docs/Model/ContentItemWriteResult.md)
- [ContentItemWriteResultResponse](docs/Model/ContentItemWriteResultResponse.md)
- [ContentItemWriteResultValidationResult](docs/Model/ContentItemWriteResultValidationResult.md)
- [CopyPartnerPresetRequest](docs/Model/CopyPartnerPresetRequest.md)
- [CreateABTestRequest](docs/Model/CreateABTestRequest.md)
- [CreateABTestRequestVariantsInner](docs/Model/CreateABTestRequestVariantsInner.md)
- [CreateCanvasRequest](docs/Model/CreateCanvasRequest.md)
- [CreateCompositionContentItemRequest](docs/Model/CreateCompositionContentItemRequest.md)
- [CreateCompositionFromPresetRequest](docs/Model/CreateCompositionFromPresetRequest.md)
- [CreateCompositionFromWidgetRequest](docs/Model/CreateCompositionFromWidgetRequest.md)
- [CreateOrganizationApiKeyRequest](docs/Model/CreateOrganizationApiKeyRequest.md)
- [CreateWidget201Response](docs/Model/CreateWidget201Response.md)
- [CreateWidget201ResponseData](docs/Model/CreateWidget201ResponseData.md)
- [CreateWorkspaceTranslationRequest](docs/Model/CreateWorkspaceTranslationRequest.md)
- [CreateWorkspaceWorkflowFromPresetRequest](docs/Model/CreateWorkspaceWorkflowFromPresetRequest.md)
- [CreateWorkspaceWorkflowRequest](docs/Model/CreateWorkspaceWorkflowRequest.md)
- [CreatedOrganizationApiKey](docs/Model/CreatedOrganizationApiKey.md)
- [CreatedOrganizationApiKeyResponse](docs/Model/CreatedOrganizationApiKeyResponse.md)
- [DeleteCompositionContentItemResponse](docs/Model/DeleteCompositionContentItemResponse.md)
- [DeleteCompositionContentItemResponseData](docs/Model/DeleteCompositionContentItemResponseData.md)
- [DeleteCompositionDataSourceResponse](docs/Model/DeleteCompositionDataSourceResponse.md)
- [DeleteCompositionDataSourceResponseData](docs/Model/DeleteCompositionDataSourceResponseData.md)
- [DeleteOrganizationApiKeyResponse](docs/Model/DeleteOrganizationApiKeyResponse.md)
- [DeleteOrganizationDomainResponse](docs/Model/DeleteOrganizationDomainResponse.md)
- [DeleteOrganizationDomainResponseData](docs/Model/DeleteOrganizationDomainResponseData.md)
- [DeleteTranslationResponse](docs/Model/DeleteTranslationResponse.md)
- [DeleteTranslationResponseData](docs/Model/DeleteTranslationResponseData.md)
- [DeleteUpload200Response](docs/Model/DeleteUpload200Response.md)
- [DeleteUpload200ResponseData](docs/Model/DeleteUpload200ResponseData.md)
- [DeleteWorkspaceABTestResponse](docs/Model/DeleteWorkspaceABTestResponse.md)
- [DeleteWorkspaceABTestResponseData](docs/Model/DeleteWorkspaceABTestResponseData.md)
- [DeleteWorkspaceWorkflow200Response](docs/Model/DeleteWorkspaceWorkflow200Response.md)
- [DesignDefaults](docs/Model/DesignDefaults.md)
- [DesignDefaultsResponse](docs/Model/DesignDefaultsResponse.md)
- [DuplicateComposition202Response](docs/Model/DuplicateComposition202Response.md)
- [DuplicateComposition202ResponseData](docs/Model/DuplicateComposition202ResponseData.md)
- [DuplicateCompositionRequest](docs/Model/DuplicateCompositionRequest.md)
- [EditorSession](docs/Model/EditorSession.md)
- [EditorSessionResponse](docs/Model/EditorSessionResponse.md)
- [Entitlement](docs/Model/Entitlement.md)
- [ErrorDetail](docs/Model/ErrorDetail.md)
- [ErrorResponse](docs/Model/ErrorResponse.md)
- [ExportCompositionEntryItems200Response](docs/Model/ExportCompositionEntryItems200Response.md)
- [ExportCompositionEntryItems200ResponseMeta](docs/Model/ExportCompositionEntryItems200ResponseMeta.md)
- [GetAiAnswersKnowledge200Response](docs/Model/GetAiAnswersKnowledge200Response.md)
- [GetAllCanvasesResponse](docs/Model/GetAllCanvasesResponse.md)
- [GetAllCanvasesResponseData](docs/Model/GetAllCanvasesResponseData.md)
- [GetAllCompositions200Response](docs/Model/GetAllCompositions200Response.md)
- [GetAllManagedUsers200Response](docs/Model/GetAllManagedUsers200Response.md)
- [GetAvailableMetricsAnswer](docs/Model/GetAvailableMetricsAnswer.md)
- [GetAvailableMetricsAnswerDataInner](docs/Model/GetAvailableMetricsAnswerDataInner.md)
- [GetAvailableMetricsAnswerResponse](docs/Model/GetAvailableMetricsAnswerResponse.md)
- [GetCompositionABGoalTargetsAnswer](docs/Model/GetCompositionABGoalTargetsAnswer.md)
- [GetCompositionABGoalTargetsAnswerData](docs/Model/GetCompositionABGoalTargetsAnswerData.md)
- [GetCompositionABGoalTargetsAnswerDataGoalsInner](docs/Model/GetCompositionABGoalTargetsAnswerDataGoalsInner.md)
- [GetCompositionABGoalTargetsAnswerDataTargetsInner](docs/Model/GetCompositionABGoalTargetsAnswerDataTargetsInner.md)
- [GetCompositionABGoalTargetsAnswerResponse](docs/Model/GetCompositionABGoalTargetsAnswerResponse.md)
- [GetCompositionContentResponse](docs/Model/GetCompositionContentResponse.md)
- [GetCompositionContentSchemaResponse](docs/Model/GetCompositionContentSchemaResponse.md)
- [GetCompositionContentSchemaResponseData](docs/Model/GetCompositionContentSchemaResponseData.md)
- [GetCompositionDataSourceResponse](docs/Model/GetCompositionDataSourceResponse.md)
- [GetCompositionDatabaseRecords200Response](docs/Model/GetCompositionDatabaseRecords200Response.md)
- [GetCompositionDesignResponse](docs/Model/GetCompositionDesignResponse.md)
- [GetCompositionDesignSchemaResponse](docs/Model/GetCompositionDesignSchemaResponse.md)
- [GetCompositionDesignSchemaResponseData](docs/Model/GetCompositionDesignSchemaResponseData.md)
- [GetCompositionEmbedSchemaResponse](docs/Model/GetCompositionEmbedSchemaResponse.md)
- [GetCompositionEmbedSchemaResponseData](docs/Model/GetCompositionEmbedSchemaResponseData.md)
- [GetCompositionEmbedSettingsResponse](docs/Model/GetCompositionEmbedSettingsResponse.md)
- [GetCompositionPreviewResponse](docs/Model/GetCompositionPreviewResponse.md)
- [GetCompositionPreviewResponseData](docs/Model/GetCompositionPreviewResponseData.md)
- [GetCompositionVersions200Response](docs/Model/GetCompositionVersions200Response.md)
- [GetCompositionsBatchRequest](docs/Model/GetCompositionsBatchRequest.md)
- [GetCompositionsBatchResponse](docs/Model/GetCompositionsBatchResponse.md)
- [GetCompositionsBatchResponseData](docs/Model/GetCompositionsBatchResponseData.md)
- [GetInvoicesByPartnerId200Response](docs/Model/GetInvoicesByPartnerId200Response.md)
- [GetLanguagePresetsAnswer](docs/Model/GetLanguagePresetsAnswer.md)
- [GetLanguagePresetsAnswerData](docs/Model/GetLanguagePresetsAnswerData.md)
- [GetLanguagePresetsAnswerResponse](docs/Model/GetLanguagePresetsAnswerResponse.md)
- [GetManagedUserEntitlementsResponse](docs/Model/GetManagedUserEntitlementsResponse.md)
- [GetManagedUserEntitlementsResponseData](docs/Model/GetManagedUserEntitlementsResponseData.md)
- [GetManagedUserStorageUsage200Response](docs/Model/GetManagedUserStorageUsage200Response.md)
- [GetManagedUserStorageUsage200ResponseData](docs/Model/GetManagedUserStorageUsage200ResponseData.md)
- [GetManagedUserStorageUsage200ResponseDataByPurpose](docs/Model/GetManagedUserStorageUsage200ResponseDataByPurpose.md)
- [GetManagedUsersByManagerIdResponse](docs/Model/GetManagedUsersByManagerIdResponse.md)
- [GetManagedUsersByManagerIdResponseData](docs/Model/GetManagedUsersByManagerIdResponseData.md)
- [GetOperationResponse](docs/Model/GetOperationResponse.md)
- [GetOperationResponseData](docs/Model/GetOperationResponseData.md)
- [GetOperationResponseDataMetadata](docs/Model/GetOperationResponseDataMetadata.md)
- [GetOrganizationApiKeyUsageLogsResponse](docs/Model/GetOrganizationApiKeyUsageLogsResponse.md)
- [GetOrganizationApiKeyUsageLogsResponseData](docs/Model/GetOrganizationApiKeyUsageLogsResponseData.md)
- [GetOrganizationApiKeys200Response](docs/Model/GetOrganizationApiKeys200Response.md)
- [GetOrganizationDomains200Response](docs/Model/GetOrganizationDomains200Response.md)
- [GetPartnerBillingOverview200Response](docs/Model/GetPartnerBillingOverview200Response.md)
- [GetPartnerEntitlementsResponse](docs/Model/GetPartnerEntitlementsResponse.md)
- [GetPartnerEntitlementsResponseData](docs/Model/GetPartnerEntitlementsResponseData.md)
- [GetPublicCompositionEmbed200Response](docs/Model/GetPublicCompositionEmbed200Response.md)
- [GetPublicCompositionEmbed200ResponseAdapters](docs/Model/GetPublicCompositionEmbed200ResponseAdapters.md)
- [GetPublicCompositionEmbed200ResponseAdaptersCaptcha](docs/Model/GetPublicCompositionEmbed200ResponseAdaptersCaptcha.md)
- [GetPublicCompositionEmbed200ResponseDataSource](docs/Model/GetPublicCompositionEmbed200ResponseDataSource.md)
- [GetPublicCompositionEmbed200ResponseDirect](docs/Model/GetPublicCompositionEmbed200ResponseDirect.md)
- [GetPublicCompositionEmbed200ResponseEntries](docs/Model/GetPublicCompositionEmbed200ResponseEntries.md)
- [GetPublicCompositionEmbed200ResponseMedia](docs/Model/GetPublicCompositionEmbed200ResponseMedia.md)
- [GetSupportedLanguagesAnswer](docs/Model/GetSupportedLanguagesAnswer.md)
- [GetSupportedLanguagesAnswerData](docs/Model/GetSupportedLanguagesAnswerData.md)
- [GetSupportedLanguagesAnswerDataLanguagesValue](docs/Model/GetSupportedLanguagesAnswerDataLanguagesValue.md)
- [GetSupportedLanguagesAnswerResponse](docs/Model/GetSupportedLanguagesAnswerResponse.md)
- [GetTranslationAnalyticsAnswer](docs/Model/GetTranslationAnalyticsAnswer.md)
- [GetTranslationAnalyticsAnswerData](docs/Model/GetTranslationAnalyticsAnswerData.md)
- [GetTranslationAnalyticsAnswerDataLanguageBreakdownInner](docs/Model/GetTranslationAnalyticsAnswerDataLanguageBreakdownInner.md)
- [GetTranslationAnalyticsAnswerDataTopPerformingLanguagesInner](docs/Model/GetTranslationAnalyticsAnswerDataTopPerformingLanguagesInner.md)
- [GetTranslationAnalyticsAnswerResponse](docs/Model/GetTranslationAnalyticsAnswerResponse.md)
- [GetWidgets200Response](docs/Model/GetWidgets200Response.md)
- [GetWidgetsBatchRequest](docs/Model/GetWidgetsBatchRequest.md)
- [GetWidgetsBatchResponse](docs/Model/GetWidgetsBatchResponse.md)
- [GetWidgetsBatchResponseData](docs/Model/GetWidgetsBatchResponseData.md)
- [GetWidgetsBatchResponseDataErrorsInner](docs/Model/GetWidgetsBatchResponseDataErrorsInner.md)
- [GetWorkspaceABTestDiagnosis200Response](docs/Model/GetWorkspaceABTestDiagnosis200Response.md)
- [GetWorkspaceABTestStatistics200Response](docs/Model/GetWorkspaceABTestStatistics200Response.md)
- [GetWorkspaceWorkflowStats200Response](docs/Model/GetWorkspaceWorkflowStats200Response.md)
- [GetWorkspaceWorkflowVersion200Response](docs/Model/GetWorkspaceWorkflowVersion200Response.md)
- [ListPartnerDemoContent200Response](docs/Model/ListPartnerDemoContent200Response.md)
- [ListPartnerPresets200Response](docs/Model/ListPartnerPresets200Response.md)
- [ListPartnerWorkflowPresets200Response](docs/Model/ListPartnerWorkflowPresets200Response.md)
- [ListUploads200Response](docs/Model/ListUploads200Response.md)
- [ListWorkspaceWorkflowCompositionOptions200Response](docs/Model/ListWorkspaceWorkflowCompositionOptions200Response.md)
- [ListWorkspaceWorkflowPresets200Response](docs/Model/ListWorkspaceWorkflowPresets200Response.md)
- [ListWorkspaceWorkflowVersions200Response](docs/Model/ListWorkspaceWorkflowVersions200Response.md)
- [ListWorkspaceWorkflows200Response](docs/Model/ListWorkspaceWorkflows200Response.md)
- [ManagedUser](docs/Model/ManagedUser.md)
- [ManagedUserContentCounts](docs/Model/ManagedUserContentCounts.md)
- [ManagedUserEntriesMeta](docs/Model/ManagedUserEntriesMeta.md)
- [ManagedUserEntriesPageSuccess](docs/Model/ManagedUserEntriesPageSuccess.md)
- [ManagedUserEntryItem](docs/Model/ManagedUserEntryItem.md)
- [ManagedUserLabel](docs/Model/ManagedUserLabel.md)
- [ManagedUserLabelResponse](docs/Model/ManagedUserLabelResponse.md)
- [ManagedUserLimits](docs/Model/ManagedUserLimits.md)
- [ManagedUserLimitsResponse](docs/Model/ManagedUserLimitsResponse.md)
- [ManagedUserOperationUsage](docs/Model/ManagedUserOperationUsage.md)
- [ManagedUserReference](docs/Model/ManagedUserReference.md)
- [ManagedUserRemoval](docs/Model/ManagedUserRemoval.md)
- [ManagedUserRemovalResponse](docs/Model/ManagedUserRemovalResponse.md)
- [ManagedUserResponse](docs/Model/ManagedUserResponse.md)
- [ManagedUserUsage](docs/Model/ManagedUserUsage.md)
- [ManagedUserUsageResponse](docs/Model/ManagedUserUsageResponse.md)
- [ManagedUserUsageTotals](docs/Model/ManagedUserUsageTotals.md)
- [MyPartner](docs/Model/MyPartner.md)
- [MyPartners](docs/Model/MyPartners.md)
- [MyPartnersResponse](docs/Model/MyPartnersResponse.md)
- [MyPartnership](docs/Model/MyPartnership.md)
- [NewComposition](docs/Model/NewComposition.md)
- [NewEditorSession](docs/Model/NewEditorSession.md)
- [NewManagedUser](docs/Model/NewManagedUser.md)
- [NewWidget](docs/Model/NewWidget.md)
- [OfferWorkflowPresetRequest](docs/Model/OfferWorkflowPresetRequest.md)
- [OfferedWorkflowPreset](docs/Model/OfferedWorkflowPreset.md)
- [OfferedWorkflowPresetList](docs/Model/OfferedWorkflowPresetList.md)
- [OfferedWorkflowPresetWidget](docs/Model/OfferedWorkflowPresetWidget.md)
- [OrganizationApiKey](docs/Model/OrganizationApiKey.md)
- [OrganizationApiKeyResponse](docs/Model/OrganizationApiKeyResponse.md)
- [OrganizationDomain](docs/Model/OrganizationDomain.md)
- [PartnerAnalyticsByManagedUser](docs/Model/PartnerAnalyticsByManagedUser.md)
- [PartnerAnalyticsByManagedUserResponse](docs/Model/PartnerAnalyticsByManagedUserResponse.md)
- [PartnerAnalyticsOfDay](docs/Model/PartnerAnalyticsOfDay.md)
- [PartnerAnalyticsOfManagedUser](docs/Model/PartnerAnalyticsOfManagedUser.md)
- [PartnerAnalyticsOfWidget](docs/Model/PartnerAnalyticsOfWidget.md)
- [PartnerAnalyticsSummary](docs/Model/PartnerAnalyticsSummary.md)
- [PartnerAnalyticsSummaryResponse](docs/Model/PartnerAnalyticsSummaryResponse.md)
- [PartnerAnalyticsTimeline](docs/Model/PartnerAnalyticsTimeline.md)
- [PartnerAnalyticsTimelineResponse](docs/Model/PartnerAnalyticsTimelineResponse.md)
- [PartnerAnalyticsTopWidgets](docs/Model/PartnerAnalyticsTopWidgets.md)
- [PartnerAnalyticsTopWidgetsResponse](docs/Model/PartnerAnalyticsTopWidgetsResponse.md)
- [PartnerBillingOverview](docs/Model/PartnerBillingOverview.md)
- [PartnerBillingOverviewBillingIntegration](docs/Model/PartnerBillingOverviewBillingIntegration.md)
- [PartnerBillingOverviewOperationalCredits](docs/Model/PartnerBillingOverviewOperationalCredits.md)
- [PartnerBillingOverviewPartner](docs/Model/PartnerBillingOverviewPartner.md)
- [PartnerContract](docs/Model/PartnerContract.md)
- [PartnerContractResponse](docs/Model/PartnerContractResponse.md)
- [PartnerCustomization](docs/Model/PartnerCustomization.md)
- [PartnerDataDatabase](docs/Model/PartnerDataDatabase.md)
- [PartnerDataDatabaseRemoval](docs/Model/PartnerDataDatabaseRemoval.md)
- [PartnerDataDatabaseRemovalResponse](docs/Model/PartnerDataDatabaseRemovalResponse.md)
- [PartnerDataDatabaseResponse](docs/Model/PartnerDataDatabaseResponse.md)
- [PartnerDemoContent](docs/Model/PartnerDemoContent.md)
- [PartnerDemoContentRemoval](docs/Model/PartnerDemoContentRemoval.md)
- [PartnerDemoFile](docs/Model/PartnerDemoFile.md)
- [PartnerDemoItem](docs/Model/PartnerDemoItem.md)
- [PartnerDemoItemResponse](docs/Model/PartnerDemoItemResponse.md)
- [PartnerDemoKind](docs/Model/PartnerDemoKind.md)
- [PartnerDemoPoster](docs/Model/PartnerDemoPoster.md)
- [PartnerEntryContextSecret](docs/Model/PartnerEntryContextSecret.md)
- [PartnerEntryContextSecretResponse](docs/Model/PartnerEntryContextSecretResponse.md)
- [PartnerEntryContextSigning](docs/Model/PartnerEntryContextSigning.md)
- [PartnerEntryContextSigningResponse](docs/Model/PartnerEntryContextSigningResponse.md)
- [PartnerExtraCreditsInvoice](docs/Model/PartnerExtraCreditsInvoice.md)
- [PartnerExtraCreditsInvoiceResponse](docs/Model/PartnerExtraCreditsInvoiceResponse.md)
- [PartnerInvoice](docs/Model/PartnerInvoice.md)
- [PartnerNotification](docs/Model/PartnerNotification.md)
- [PartnerNotificationDefaultRecipients](docs/Model/PartnerNotificationDefaultRecipients.md)
- [PartnerNotificationDelivery](docs/Model/PartnerNotificationDelivery.md)
- [PartnerNotificationDeliveryLog](docs/Model/PartnerNotificationDeliveryLog.md)
- [PartnerNotificationDeliveryLogResponse](docs/Model/PartnerNotificationDeliveryLogResponse.md)
- [PartnerNotificationDeliveryResponse](docs/Model/PartnerNotificationDeliveryResponse.md)
- [PartnerNotificationEvent](docs/Model/PartnerNotificationEvent.md)
- [PartnerNotificationEventType](docs/Model/PartnerNotificationEventType.md)
- [PartnerNotificationPage](docs/Model/PartnerNotificationPage.md)
- [PartnerNotificationPageResponse](docs/Model/PartnerNotificationPageResponse.md)
- [PartnerNotificationSettings](docs/Model/PartnerNotificationSettings.md)
- [PartnerNotificationSettingsChange](docs/Model/PartnerNotificationSettingsChange.md)
- [PartnerNotificationSettingsChangeResponse](docs/Model/PartnerNotificationSettingsChangeResponse.md)
- [PartnerNotificationSettingsResponse](docs/Model/PartnerNotificationSettingsResponse.md)
- [PartnerNotificationTestEventRequest](docs/Model/PartnerNotificationTestEventRequest.md)
- [PartnerNotificationTestEventResult](docs/Model/PartnerNotificationTestEventResult.md)
- [PartnerNotificationTestEventResultResponse](docs/Model/PartnerNotificationTestEventResultResponse.md)
- [PartnerPreset](docs/Model/PartnerPreset.md)
- [PartnerPresetCopy](docs/Model/PartnerPresetCopy.md)
- [PartnerPresetCopyResponse](docs/Model/PartnerPresetCopyResponse.md)
- [PartnerPresetRemoval](docs/Model/PartnerPresetRemoval.md)
- [PartnerPresetRemovalResponse](docs/Model/PartnerPresetRemovalResponse.md)
- [PartnerPresetResponse](docs/Model/PartnerPresetResponse.md)
- [PartnerReportPage](docs/Model/PartnerReportPage.md)
- [PartnerReportPeriod](docs/Model/PartnerReportPeriod.md)
- [PartnerStorageDestination](docs/Model/PartnerStorageDestination.md)
- [PartnerStorageDestinationResponse](docs/Model/PartnerStorageDestinationResponse.md)
- [PartnerStorageRemoval](docs/Model/PartnerStorageRemoval.md)
- [PartnerStorageRemovalResponse](docs/Model/PartnerStorageRemovalResponse.md)
- [PartnerStorageUsage](docs/Model/PartnerStorageUsage.md)
- [PartnerStorageUsageOfManagedUser](docs/Model/PartnerStorageUsageOfManagedUser.md)
- [PartnerStorageUsageResponse](docs/Model/PartnerStorageUsageResponse.md)
- [PartnerStorageUsageTotals](docs/Model/PartnerStorageUsageTotals.md)
- [PatchBrandKitAssetRequest](docs/Model/PatchBrandKitAssetRequest.md)
- [PatchBrandKitRequest](docs/Model/PatchBrandKitRequest.md)
- [PatchBrandKitRequestFonts](docs/Model/PatchBrandKitRequestFonts.md)
- [PatchBrandKitRequestSpacing](docs/Model/PatchBrandKitRequestSpacing.md)
- [PostBrandKitIconRequest](docs/Model/PostBrandKitIconRequest.md)
- [PostPublicCompositionEmbedStatus200Response](docs/Model/PostPublicCompositionEmbedStatus200Response.md)
- [PostPublicCompositionEmbedStatus200ResponseData](docs/Model/PostPublicCompositionEmbedStatus200ResponseData.md)
- [PostPublicCompositionEmbedStatusRequest](docs/Model/PostPublicCompositionEmbedStatusRequest.md)
- [PublicAdapterCallError](docs/Model/PublicAdapterCallError.md)
- [PublicAdapterCallRequest](docs/Model/PublicAdapterCallRequest.md)
- [PublicAdapterCallResult](docs/Model/PublicAdapterCallResult.md)
- [PublicAdapterCallResultData](docs/Model/PublicAdapterCallResultData.md)
- [PublicAdapterFileResult](docs/Model/PublicAdapterFileResult.md)
- [PublicAdapterFileResultData](docs/Model/PublicAdapterFileResultData.md)
- [PublicAdapterFileResultDataFile](docs/Model/PublicAdapterFileResultDataFile.md)
- [PublicCompositionEntryCreated](docs/Model/PublicCompositionEntryCreated.md)
- [PublicCompositionEntryCreatedData](docs/Model/PublicCompositionEntryCreatedData.md)
- [PublicCompositionEntryRequest](docs/Model/PublicCompositionEntryRequest.md)
- [PublicEmbedFailure](docs/Model/PublicEmbedFailure.md)
- [PublicEmbedFailureDetails](docs/Model/PublicEmbedFailureDetails.md)
- [PublicEmbedFailureError](docs/Model/PublicEmbedFailureError.md)
- [PublicWorkflow](docs/Model/PublicWorkflow.md)
- [PublicWorkflowEventsAccepted](docs/Model/PublicWorkflowEventsAccepted.md)
- [PublicWorkflowEventsRequest](docs/Model/PublicWorkflowEventsRequest.md)
- [PublicWorkflowEventsRequestEventsInner](docs/Model/PublicWorkflowEventsRequestEventsInner.md)
- [PublicWorkflowEventsRequestHeightsInner](docs/Model/PublicWorkflowEventsRequestHeightsInner.md)
- [PublicWorkflowResponse](docs/Model/PublicWorkflowResponse.md)
- [PublicWorkflowTranslation](docs/Model/PublicWorkflowTranslation.md)
- [PublishWorkspaceWorkflow200Response](docs/Model/PublishWorkspaceWorkflow200Response.md)
- [PublishWorkspaceWorkflowRequest](docs/Model/PublishWorkspaceWorkflowRequest.md)
- [PurposeStorageBucket](docs/Model/PurposeStorageBucket.md)
- [PutBrandKitRequest](docs/Model/PutBrandKitRequest.md)
- [RemoveAiAnswersKnowledgeDocument200Response](docs/Model/RemoveAiAnswersKnowledgeDocument200Response.md)
- [RemoveLanguageFromTranslationAnswer](docs/Model/RemoveLanguageFromTranslationAnswer.md)
- [RemoveLanguageFromTranslationAnswerResponse](docs/Model/RemoveLanguageFromTranslationAnswerResponse.md)
- [RemovePartnerDemoContent200Response](docs/Model/RemovePartnerDemoContent200Response.md)
- [RemovePartnerWorkflowPreset200Response](docs/Model/RemovePartnerWorkflowPreset200Response.md)
- [ReportPublicWorkflowEvents200Response](docs/Model/ReportPublicWorkflowEvents200Response.md)
- [RequestExtraCredits](docs/Model/RequestExtraCredits.md)
- [ResponseMeta](docs/Model/ResponseMeta.md)
- [RetranslateExperimentRequest](docs/Model/RetranslateExperimentRequest.md)
- [RetranslateExperimentResponse](docs/Model/RetranslateExperimentResponse.md)
- [RevokeManagedUserEditorSessionsResponse](docs/Model/RevokeManagedUserEditorSessionsResponse.md)
- [RevokeManagedUserEditorSessionsResponseData](docs/Model/RevokeManagedUserEditorSessionsResponseData.md)
- [SaveWorkspaceWorkflowRequest](docs/Model/SaveWorkspaceWorkflowRequest.md)
- [SetAdapterConnectionRequest](docs/Model/SetAdapterConnectionRequest.md)
- [SetCompositionDataSourceRequest](docs/Model/SetCompositionDataSourceRequest.md)
- [SetDynamicContentRequest](docs/Model/SetDynamicContentRequest.md)
- [SetDynamicContentResponse](docs/Model/SetDynamicContentResponse.md)
- [SetDynamicContentResponseData](docs/Model/SetDynamicContentResponseData.md)
- [SetDynamicContentResponseDataValidationResult](docs/Model/SetDynamicContentResponseDataValidationResult.md)
- [SetManagedUserLimitsRequest](docs/Model/SetManagedUserLimitsRequest.md)
- [SetPartnerDataDatabaseRequest](docs/Model/SetPartnerDataDatabaseRequest.md)
- [SetPartnerDesignDefaultsRequest](docs/Model/SetPartnerDesignDefaultsRequest.md)
- [SetPartnerPresetRequest](docs/Model/SetPartnerPresetRequest.md)
- [SetPartnerStorageDestinationRequest](docs/Model/SetPartnerStorageDestinationRequest.md)
- [SetPartnerWorkflowPreset200Response](docs/Model/SetPartnerWorkflowPreset200Response.md)
- [SetWorkspaceABTestDurationAnswer](docs/Model/SetWorkspaceABTestDurationAnswer.md)
- [SetWorkspaceABTestDurationAnswerResponse](docs/Model/SetWorkspaceABTestDurationAnswerResponse.md)
- [SetWorkspaceABTestDurationRequest](docs/Model/SetWorkspaceABTestDurationRequest.md)
- [StopWorkspaceABTestAnswer](docs/Model/StopWorkspaceABTestAnswer.md)
- [StopWorkspaceABTestAnswerResponse](docs/Model/StopWorkspaceABTestAnswerResponse.md)
- [StopWorkspaceABTestRequest](docs/Model/StopWorkspaceABTestRequest.md)
- [SuccessResponse](docs/Model/SuccessResponse.md)
- [Translation](docs/Model/Translation.md)
- [TranslationAnswer](docs/Model/TranslationAnswer.md)
- [TranslationAnswerResponse](docs/Model/TranslationAnswerResponse.md)
- [TranslationListResponse](docs/Model/TranslationListResponse.md)
- [TranslationListResponseData](docs/Model/TranslationListResponseData.md)
- [TranslationRevisionRequest](docs/Model/TranslationRevisionRequest.md)
- [TranslationVariant](docs/Model/TranslationVariant.md)
- [TranslationWithMessageResponse](docs/Model/TranslationWithMessageResponse.md)
- [TranslationWithMessageResponseData](docs/Model/TranslationWithMessageResponseData.md)
- [UpdateABTestRequest](docs/Model/UpdateABTestRequest.md)
- [UpdateABTestRequestVariantsInner](docs/Model/UpdateABTestRequestVariantsInner.md)
- [UpdateCanvasRequest](docs/Model/UpdateCanvasRequest.md)
- [UpdateComposition](docs/Model/UpdateComposition.md)
- [UpdateCompositionStatusRequest](docs/Model/UpdateCompositionStatusRequest.md)
- [UpdateDomainRequest](docs/Model/UpdateDomainRequest.md)
- [UpdateManagedUser](docs/Model/UpdateManagedUser.md)
- [UpdateOrganizationApiKeyRequest](docs/Model/UpdateOrganizationApiKeyRequest.md)
- [UpdateOrganizationDomainResponse](docs/Model/UpdateOrganizationDomainResponse.md)
- [UpdatePartnerDemoContentRequest](docs/Model/UpdatePartnerDemoContentRequest.md)
- [UpdatePartnerEntryContextSigningRequest](docs/Model/UpdatePartnerEntryContextSigningRequest.md)
- [UpdatePartnerNotificationSettingsRequest](docs/Model/UpdatePartnerNotificationSettingsRequest.md)
- [UpdateTranslationStatusAnswer](docs/Model/UpdateTranslationStatusAnswer.md)
- [UpdateTranslationStatusAnswerResponse](docs/Model/UpdateTranslationStatusAnswerResponse.md)
- [UpdateTranslationStatusRequest](docs/Model/UpdateTranslationStatusRequest.md)
- [Upload](docs/Model/Upload.md)
- [UploadLimits](docs/Model/UploadLimits.md)
- [UploadLimitsResponse](docs/Model/UploadLimitsResponse.md)
- [UploadResponse](docs/Model/UploadResponse.md)
- [ValidateCompositionContentResponse](docs/Model/ValidateCompositionContentResponse.md)
- [ValidateCompositionContentResponseData](docs/Model/ValidateCompositionContentResponseData.md)
- [ValidateToken200Response](docs/Model/ValidateToken200Response.md)
- [ValidateToken200ResponseData](docs/Model/ValidateToken200ResponseData.md)
- [ValidateToken200ResponseDataProjectsInner](docs/Model/ValidateToken200ResponseDataProjectsInner.md)
- [ValidateToken200ResponseDataWorkspace](docs/Model/ValidateToken200ResponseDataWorkspace.md)
- [ValidateWorkspaceGoalTrackingAnswer](docs/Model/ValidateWorkspaceGoalTrackingAnswer.md)
- [ValidateWorkspaceGoalTrackingAnswerData](docs/Model/ValidateWorkspaceGoalTrackingAnswerData.md)
- [ValidateWorkspaceGoalTrackingAnswerDataIssuesInner](docs/Model/ValidateWorkspaceGoalTrackingAnswerDataIssuesInner.md)
- [ValidateWorkspaceGoalTrackingAnswerResponse](docs/Model/ValidateWorkspaceGoalTrackingAnswerResponse.md)
- [ValidateWorkspaceGoalTrackingRequest](docs/Model/ValidateWorkspaceGoalTrackingRequest.md)
- [ValidateWorkspaceGoalTrackingRequestVariantsInner](docs/Model/ValidateWorkspaceGoalTrackingRequestVariantsInner.md)
- [Widget](docs/Model/Widget.md)
- [Workflow](docs/Model/Workflow.md)
- [WorkflowCompositionAction](docs/Model/WorkflowCompositionAction.md)
- [WorkflowCompositionField](docs/Model/WorkflowCompositionField.md)
- [WorkflowCompositionOption](docs/Model/WorkflowCompositionOption.md)
- [WorkflowCompositionOptionActions](docs/Model/WorkflowCompositionOptionActions.md)
- [WorkflowCompositionOptionInputs](docs/Model/WorkflowCompositionOptionInputs.md)
- [WorkflowCompositionOptions](docs/Model/WorkflowCompositionOptions.md)
- [WorkflowConditionCase](docs/Model/WorkflowConditionCase.md)
- [WorkflowConditionTest](docs/Model/WorkflowConditionTest.md)
- [WorkflowCounter](docs/Model/WorkflowCounter.md)
- [WorkflowDetail](docs/Model/WorkflowDetail.md)
- [WorkflowDetailAllOfLastEditedBy](docs/Model/WorkflowDetailAllOfLastEditedBy.md)
- [WorkflowDetailResponse](docs/Model/WorkflowDetailResponse.md)
- [WorkflowEdge](docs/Model/WorkflowEdge.md)
- [WorkflowFailureReason](docs/Model/WorkflowFailureReason.md)
- [WorkflowFailureReasonCounter](docs/Model/WorkflowFailureReasonCounter.md)
- [WorkflowFieldReference](docs/Model/WorkflowFieldReference.md)
- [WorkflowGraph](docs/Model/WorkflowGraph.md)
- [WorkflowIssue](docs/Model/WorkflowIssue.md)
- [WorkflowList](docs/Model/WorkflowList.md)
- [WorkflowNode](docs/Model/WorkflowNode.md)
- [WorkflowNodePosition](docs/Model/WorkflowNodePosition.md)
- [WorkflowPresetChoice](docs/Model/WorkflowPresetChoice.md)
- [WorkflowPresetChoices](docs/Model/WorkflowPresetChoices.md)
- [WorkflowPresetRemoval](docs/Model/WorkflowPresetRemoval.md)
- [WorkflowPresetWidget](docs/Model/WorkflowPresetWidget.md)
- [WorkflowPublishResult](docs/Model/WorkflowPublishResult.md)
- [WorkflowRemoved](docs/Model/WorkflowRemoved.md)
- [WorkflowResponse](docs/Model/WorkflowResponse.md)
- [WorkflowSchedule](docs/Model/WorkflowSchedule.md)
- [WorkflowStats](docs/Model/WorkflowStats.md)
- [WorkflowStatus](docs/Model/WorkflowStatus.md)
- [WorkflowTrigger](docs/Model/WorkflowTrigger.md)
- [WorkflowTriggerValuesInner](docs/Model/WorkflowTriggerValuesInner.md)
- [WorkflowVersion](docs/Model/WorkflowVersion.md)
- [WorkflowVersionDetail](docs/Model/WorkflowVersionDetail.md)
- [WorkflowVersionList](docs/Model/WorkflowVersionList.md)
- [WorkflowVersionPublishedBy](docs/Model/WorkflowVersionPublishedBy.md)

## Authorization

Authentication schemes defined for the API:
### apiKeyAuth

- **Type**: Bearer authentication (JWT)

### bearerAuth

- **Type**: Bearer authentication (JWT)

### BearerAuth

- **Type**: Bearer authentication (JWT)

### ApiKeyAuth

- **Type**: API key
- **API key parameter name**: Authorization
- **Location**: HTTP header


### webhookSignature

- **Type**: API key
- **API key parameter name**: X-Webhook-Signature
- **Location**: HTTP header


## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author



## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `1.0.0`
    - Package version: `3.13.3`
    - Generator version: `7.9.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`

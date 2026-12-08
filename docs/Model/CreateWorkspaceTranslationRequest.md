# # CreateWorkspaceTranslationRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  |
**description** | **string** |  | [optional]
**root_composition_id** | **string** | The composition to translate (needed). It must be one the credential may use; for a call made for one managed user (&#x60;X-Managed-User-Id&#x60;), one of that customer&#39;s own compositions. | [optional]
**root_language** | **string** | The language the composition is written in (needed) | [optional]
**selected_languages** | **string[]** | The languages to make a copy in, one translated copy for each (needed) | [optional]
**project_id** | **string** | The project to file the translation in. Left out, the translation goes in the project of the composition it translates (a composition is in one project); sent, it must be that same project, or the call is refused with 400 and &#x60;PROJECT_MISMATCH&#x60;. You must be able to edit that project: 403 &#x60;PROJECT_READ_ONLY&#x60; when you can only look at it, 404 &#x60;PROJECT_NOT_FOUND&#x60; when you are not part of it or it is in another workspace. The copy made for each language is in the same project. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

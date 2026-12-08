# # UpdateComposition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Updated name of the composition | [optional]
**widget_id** | **string** | Updated widget ID | [optional]
**content** | **object** | Updated content data | [optional]
**status** | **string** | Updated status | [optional]
**embed_settings** | **object** | Updated embed settings | [optional]
**design** | **object** | Updated design settings | [optional]
**database_schema** | **object** | Tables to make for the composition, in the shape &#x60;createComposition&#x60; takes (&#x60;{ \&quot;tables\&quot;: [ ... ] }&#x60;, with the same names, types, defaults and limits). Only the tables that are missing are made. A table that already exists is never changed or dropped: it keeps its columns, so a column added to the declaration is not added to it. (Tables made from the widget&#39;s own file are the one exception, brought up to date when the widget is published; see &#x60;source&#x60; on &#x60;createComposition&#x60;.) A declaration that cannot be used is refused with &#x60;400&#x60; and &#x60;INVALID_DATABASE_SCHEMA&#x60;. When the composition is saved but its tables cannot be made just now, &#x60;meta.warnings&#x60; says so: send the same &#x60;databaseSchema&#x60; again to retry. | [optional]
**project_id** | **string** | The project to file the composition in, for a composition that is in no project yet (a project you are part of and may change, that the key or connection covers). A composition that is in a project stays in it: sending that project changes nothing, and sending another is refused (409, &#x60;COMPOSITION_PROJECT_FIXED&#x60;). Send &#x60;projectId&#x60; to &#x60;updateWidget&#x60; to move the widget: it files the widget and all of its compositions in the other project. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

# # CreateWidget201ResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Unique identifier for the widget. | [optional]
**creator_id** | **string** | ID of the user who created the widget. | [optional]
**name** | **string** | Name of the widget. | [optional]
**description** | **string** | Description of the widget&#39;s purpose and functionality. | [optional]
**type** | **string** | Type of widget (e.g., chart, form, gallery). | [optional]
**content** | **array<string,mixed>** | Content configuration for the widget. | [optional]
**is_public** | **bool** | Whether the widget is publicly available. | [optional]
**is_draft** | **bool** | Whether the widget is a draft. | [optional]
**share_id** | **string** | Unique ID for sharing the widget publicly. | [optional]
**created_at** | **\DateTime** | When the widget was created. | [optional]
**updated_at** | **\DateTime** | When the widget was last updated. | [optional]
**js_path** | **string** | Path to the JavaScript file for this widget. | [optional]
**thumbnail_svg** | **string** | A small line drawing of the widget, as an SVG on a 32 x 32 canvas (a few flat shapes only, drawn in currentColor, no script, style, text, link or image). Show it as a mask, 32 pixels wide, in the middle of the standard grey tile, in the darker grey. Null until one is drawn. | [optional]
**canvas_id** | **string** | ID of the canvas associated with this widget. | [optional]
**repo_id** | **string** | Repository identifier for source code. | [optional]
**database_id** | **string** | Legacy. The name of a Neon database that an earlier version made for this widget. A widget has no database now (what the visitors of a composition leave is kept in the tables of that composition), so widgets made now have none. | [optional]
**version** | **float** | Version number of the widget. | [optional]
**last_commit_sha** | **string** | Latest Git commit SHA of the widget&#39;s code repository. | [optional]
**has_unpublished_changes** | **bool** | True when the widget was published at least once and the latest saved commit differs from the published commit. Never-published drafts are false. | [optional]
**published_at** | **\DateTime** | ISO timestamp of the last publish, or null when the widget was never published. | [optional]
**organization_id** | **string** | Organization ID if created in an organization workspace. | [optional]
**project_folder** | **string** | Project folder reference for organization widgets. | [optional]
**workspace_type** | **string** | Workspace type when created. | [optional]
**managed_user_id** | **string** | The managed user the widget was made for, or null when it is your own. List one managed user&#39;s widgets with the &#x60;managedUserId&#x60; or &#x60;managedUserExternalId&#x60; query parameter of &#x60;getWidgets&#x60;. | [optional]
**warnings** | **string[]** | What did not go through, when the widget was created without all of its parts (for example, the canvas it sits on could not be told that this is its main widget). Absent when everything did. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

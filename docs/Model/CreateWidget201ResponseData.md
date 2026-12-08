# # CreateWidget201ResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Unique identifier for the widget. | [optional]
**name** | **string** | Name of the widget. | [optional]
**description** | **string** | Description of the widget&#39;s purpose and functionality. | [optional]
**type** | **string** | Type of widget (e.g., chart, form, gallery). | [optional]
**content** | **array<string,mixed>** | Content configuration for the widget. | [optional]
**is_public** | **bool** | Whether the widget is publicly available. | [optional]
**is_draft** | **bool** | Whether the widget is a draft. | [optional]
**created_at** | **\DateTime** | When the widget was created. | [optional]
**updated_at** | **\DateTime** | When the widget was last updated. | [optional]
**thumbnail_url** | **string** | The widget&#39;s thumbnail: a picture of the widget, at a public address you can use as the &#x60;src&#x60; of an image. Widgetic makes it itself, a little after the widget&#39;s last build, when the widget has none. It is null until then, and for a widget that was never built. The address changes when the picture is replaced, so read it again rather than keeping it. Every composition made from the widget shows this same thumbnail. | [optional]
**thumbnail_svg** | **string** | A small line drawing of the widget, as an SVG on a 20 x 20 canvas (a few flat shapes only, one line of 1.33 drawn in currentColor, no script, style, text, link or image). Show it as a mask, 20 pixels wide, in the middle of the standard grey tile, in the darker grey. Widgetic draws it itself, a few minutes after the widget&#39;s last build, when the widget has none. It is null until then, for a widget that was never built and when the drawing could not be made, and a widget need not have one: when it is null, show &#x60;thumbnailUrl&#x60;. Every composition made from the widget shows this same drawing. | [optional]
**canvas_id** | **string** | The canvas the widget is on. A canvas holds one widget. | [optional]
**has_unpublished_changes** | **bool** | True when the widget was published at least once and the latest saved commit differs from the published commit. Never-published drafts are false. | [optional]
**published_at** | **\DateTime** | ISO timestamp of the last publish, or null when the widget was never published. | [optional]
**organization_id** | **string** | Organization ID if created in an organization workspace. | [optional]
**managed_user_id** | **string** | The managed user the widget was made for, or null when it is your own. List one managed user&#39;s widgets with the &#x60;managedUserId&#x60; or &#x60;managedUserExternalId&#x60; query parameter of &#x60;getWidgets&#x60;. | [optional]
**managed_user_external_id** | **string** | Your own id for that managed user (the &#x60;externalId&#x60; you registered it with). Only in the contents of a project of a partner&#39;s own workspace (&#x60;getProjectContents&#x60;); null for what is the account&#39;s own. | [optional]
**warnings** | **string[]** | What did not go through, when the widget was created without all of its parts (for example, the canvas it sits on could not be told that this is its main widget). Absent when everything did. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

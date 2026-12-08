# # Upload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  |
**url** | **string** | The public address of the stored file |
**mime_type** | **string** | The type of the stored file. A HEIC or HEIF photo is stored as &#x60;image/jpeg&#x60;. |
**file_name** | **string** |  |
**file_size** | **int** | Size of the stored file, in bytes |
**width** | **int** | Width in pixels, for images | [optional]
**height** | **int** | Height in pixels, for images | [optional]
**storage_key** | **string** | Where the file sits in its storage bucket |
**context_type** | **string** | What the file was uploaded for. Media for widget content is &#x60;content-property&#x60;. |
**source** | **string** | Which part of the product, or which client, uploaded the file. &#x60;widget-visitor-upload&#x60; is a file a visitor sent through a widget&#39;s upload adapter; it cannot be asked for when uploading. |
**widget_id** | **string** |  | [optional]
**conversation_id** | **string** |  | [optional]
**project_id** | **string** | The project whose Files the file is in. Everyone who can open the project can read the file, and everyone who can change what is in the project can delete it, whoever uploaded it. Null for a file a visitor sent through a widget (&#x60;widget-visitor-upload&#x60;) and for the brand kit&#39;s fonts and logos, which belong to the workspace. | [optional]
**managed_user_id** | **string** | The managed user the file was uploaded for, or null when it is the account&#39;s own. List one managed user&#39;s files with the &#x60;managed_user_id&#x60; or &#x60;managed_user_external_id&#x60; query parameter of &#x60;listUploads&#x60;. | [optional]
**managed_user_external_id** | **string** | Your own id for that managed user (the &#x60;externalId&#x60; you registered it with). Only in the list of a partner&#39;s own workspace (&#x60;listUploads&#x60;); null for the account&#39;s own files. | [optional]
**purpose** | **string** | Where in the product the partner uses the file, or null when unknown | [optional]
**library_folder_path** | **string** | The Media Library folder the file belongs to when it is part of the brand kit (for example &#x60;Brand kit/Fonts/Inter&#x60; or &#x60;Brand kit/Logos&#x60;), or null for every other file | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

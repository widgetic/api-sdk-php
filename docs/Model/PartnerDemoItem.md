# # PartnerDemoItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  |
**kind** | **string** | What the file is. Read from the file and never changed. |
**name** | **string** | The name widgets are given for the item (&#x60;w_&#x60; and 16 letters and digits). Made when the item is added and never changed. |
**label** | **string** | A name for you to recognise the item by. Widgets never show it. |
**position** | **int** | Where it stands in the series of its kind. Smallest first; the same position is ordered by the day it was added. |
**active** | **bool** | Whether widgets are offered it. An item that is off stays in the library and its address keeps working. |
**status** | **string** | &#x60;ready&#x60;: widgets can be given the file. &#x60;file_removed&#x60;: the upload it held was deleted. &#x60;file_unavailable&#x60;: the file exists and must not be shown (it was quarantined or found infected). An item that is not &#x60;ready&#x60; is offered to no widget until it is given a file. |
**file** | [**\WidgeticApi\Model\PartnerDemoFile**](PartnerDemoFile.md) | Null unless &#x60;status&#x60; is &#x60;ready&#x60;. |
**poster** | [**\WidgeticApi\Model\PartnerDemoPoster**](PartnerDemoPoster.md) | A video&#39;s poster image. Null for any other kind and for a video without one. |
**address** | **string** | The address widgets are given for the file (&#x60;&lt;api&gt;/demo-media/&lt;name&gt;.&lt;extension&gt;&#x60;). Null while the item has no file to show. |
**poster_address** | **string** | The address widgets are given for the poster. Null without one. |
**created_at** | **\DateTime** |  |
**updated_at** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

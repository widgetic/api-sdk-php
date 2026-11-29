# # PublicWorkflowEventsRequestEventsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**k** | **string** | &#x60;n&#x60; a visitor reached a block, &#x60;e&#x60; a visitor took a connection, &#x60;f&#x60; moving a visitor on failed. |
**id** | **string** | The block or connection counted. |
**c** | **int** | How many times (1 when not given). | [optional]
**r** | **string** | Only on an &#x60;f&#x60; event: why moving the visitor on failed. &#x60;t&#x60; the composition did not appear in time, &#x60;e&#x60; the widget in it reported an error, &#x60;b&#x60; the composition could not be built, &#x60;o&#x60; another reason (a step was already on its way, or the page was going away). Left out by an embed that does not say why; a letter this server does not know is read as left out, and the failure is still counted. On an &#x60;n&#x60; or an &#x60;e&#x60; event it is ignored. Never a message: one letter, so that nothing a visitor typed can ride on it. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

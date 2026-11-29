# # WidgetClarificationQuestion

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | &#x60;q1&#x60;, &#x60;q2&#x60;, ... |
**question** | **string** |  |
**recommended_word** | **string** | The localized word placed in parentheses on the recommended option&#39;s label (default &#x60;Recommended&#x60;). |
**options** | [**\WidgeticApi\Model\WidgetClarificationOption[]**](WidgetClarificationOption.md) | Two to five options with the recommended one first; empty for a question answered in words only. |
**allow_other** | **bool** | Whether the person may answer in their own words (the \&quot;Other...\&quot; row). Always true when there are no options. |
**allow_multiple** | **bool** | Whether the person may choose more than one option. The assistant sets it for each question on its own: false (one answer) unless the answer can hold several things at once (which sections, which platforms), so a card may mix both kinds. Always false when there are fewer than two options. Several choices go back in one &#x60;answer&#x60;, one per line. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

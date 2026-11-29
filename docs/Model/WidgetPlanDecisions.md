# # WidgetPlanDecisions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**libraries** | [**\WidgeticApi\Model\WidgetPlanDecisionsLibrariesInner[]**](WidgetPlanDecisionsLibrariesInner.md) |  |
**adapters** | [**\WidgeticApi\Model\WidgetPlanDecisionsAdaptersInner[]**](WidgetPlanDecisionsAdaptersInner.md) | The adapters the adapter stage attached on this turn. Empty while that stage is not applied. |
**look** | **string** | What the widget should look like, from what the person provided (words, pictures, a copied page, a Figma frame). May be empty. |
**motion** | **string[]** | The animations to apply. At most 3. |
**improvements** | **string[]** | Improvements that do not change what was asked. At most 3. |
**notes** | **string[]** | Anything else particular to this widget. At most 3. |
**responsive** | [**\WidgeticApi\Model\WidgetPlanDecisionsResponsive**](WidgetPlanDecisionsResponsive.md) |  | [optional]
**elements** | **string[]** | What a Convert-to-Widget sketch shows: one short phrase per drawn element, in layout order. Empty when the request has no sketch. At most 12. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

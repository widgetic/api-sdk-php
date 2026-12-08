# # MyPartnership

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**phase** | **string** | &#x60;in_force&#x60; while no end date is set. &#x60;ending&#x60; from the day an end date is set until it has passed. &#x60;winding_down&#x60; for 60 days after it. &#x60;closed&#x60; after that. &#x60;erased&#x60; once Widgetic has erased what it held for the partner. |
**ends_on** | **\DateTime** | The last day the partnership is in force; null while no end date is set |
**wind_down_ends_on** | **\DateTime** | The last day of the wind-down; the day after it the partnership is closed. Null while no end date is set |
**days_left** | **int** | The whole days left in the current phase: to the end date while &#x60;ending&#x60;, to the end of the wind-down while &#x60;winding_down&#x60; (0 on the last day of each). Null in every other phase. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

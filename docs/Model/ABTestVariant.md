# # ABTestVariant

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Unique identifier for the variant | [optional]
**ab_test_id** | **string** | ID of the parent A/B test | [optional]
**composition_id** | **string** | ID of the composition this variant uses | [optional]
**name** | **string** | Display name for the variant | [optional]
**description** | **string** | Optional description of the variant | [optional]
**traffic_percentage** | **float** | Percentage of traffic allocated to this variant | [optional]
**goal_target** | **string** | The element inside this version&#39;s widget that counts as the goal (a CSS selector), or null when the goal counts anywhere in the widget | [optional]
**embed_code** | **string** | Generated embed code for this variant | [optional]
**total_impressions** | **int** | Total number of impressions recorded | [optional]
**total_conversions** | **int** | Total number of conversions recorded | [optional]
**conversion_rate** | **float** | Calculated conversion rate | [optional]
**created_at** | **\DateTime** | When the variant was created | [optional]
**updated_at** | **\DateTime** | When the variant was last updated | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

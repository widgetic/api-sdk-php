# # ABTestStatisticsVariantsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**variant_id** | **string** |  | [optional]
**variant_name** | **string** |  | [optional]
**impressions** | **int** | Visitors who saw this version | [optional]
**conversions** | **int** | Visitors who converted in this version | [optional]
**raw_impressions** | **int** | Every impression event of this version, a returning visitor counted each time | [optional]
**raw_conversions** | **int** | Every conversion event of this version, a repeat click counted each time | [optional]
**conversion_rate** | **float** | Conversions divided by impressions, as a fraction between 0 and 1 | [optional]
**confidence_interval_lower** | **float** | Lower bound of the conversion rate&#39;s confidence interval (Wilson score) | [optional]
**confidence_interval_upper** | **float** | Upper bound of the conversion rate&#39;s confidence interval (Wilson score) | [optional]
**z_score** | **float** | Z-score of the version&#39;s rate against the control&#39;s | [optional]
**p_value** | **float** | P-value of the version&#39;s rate against the control&#39;s | [optional]
**is_winner** | **bool** | Whether the test ended with this version as the winner | [optional]
**lift_percentage** | **float** | How much better the version converts than the control, in percent | [optional]
**statistical_significance** | **float** | The test&#39;s confidence level when this version is significantly BETTER than the control, and 0 otherwise | [optional]
**significantly_worse** | **bool** | True when this version is significantly WORSE than the control at the test&#39;s confidence level | [optional]
**bayesian_probability_to_beat_control** | **float** | Probability, between 0 and 1, that the version beats the control | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

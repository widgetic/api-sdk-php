# # ABTestStatisticsOverall

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_impressions** | **int** | Visitors who were shown a version (impression events for tests recorded before visitors were counted; see counting) | [optional]
**total_conversions** | **int** | Visitors who converted, across all versions | [optional]
**total_impression_events** | **int** | Every impression event received, a returning visitor counted each time | [optional]
**total_conversion_events** | **int** | Every conversion event received, a repeat click counted each time | [optional]
**counting** | **string** | What the counts and every rate and p-value are made of. &#x60;visitors&#x60;: one count per visitor. &#x60;events&#x60;: a test recorded before visitors were counted, which only has event counts. | [optional]
**overall_conversion_rate** | **float** | Conversions divided by impressions, as a fraction between 0 and 1 | [optional]
**statistical_power** | **float** | The power of the test to see a real 10% relative lift over the control&#39;s rate, with the visitors its smallest version has so far (between 0 and 1). 0 until the control has a conversion rate to plan from. | [optional]
**sample_size_needed_per_variant** | **int** | Visitors each version needs for 80% power at that lift; null while it cannot be worked out | [optional]
**sample_ratio_mismatch** | [**\WidgeticApi\Model\ABTestStatisticsOverallSampleRatioMismatch**](ABTestStatisticsOverallSampleRatioMismatch.md) |  | [optional]
**confidence_level** | **float** | The confidence the test is judged at, as a fraction (0.95 for 95%) | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

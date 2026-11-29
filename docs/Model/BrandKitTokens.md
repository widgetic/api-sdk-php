# # BrandKitTokens

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**colors** | [**\WidgeticApi\Model\BrandColor[]**](BrandColor.md) |  |
**fonts** | [**\WidgeticApi\Model\BrandKitTokensFonts**](BrandKitTokensFonts.md) |  |
**text_styles** | [**\WidgeticApi\Model\BrandTextStyle[]**](BrandTextStyle.md) | The owner&#39;s text styles (family, weight and size). When there are some, they are what every widget made with the kit is told about type and the fonts by role are not used; with none, the fonts by role apply. A font file that is deleted takes the text styles made from it with it. Left out when the kit has none. | [optional]
**spacing** | [**\WidgeticApi\Model\BrandSpacing**](BrandSpacing.md) |  |
**instructions** | **string** | The kit owner&#39;s own style notes, taken into account in every widget made with the kit, for example \&quot;Use the dark color as the background always and the light color for titles\&quot;. They are about how a widget looks and never about what it holds, and what a request names itself wins over them. Left out, Widgetic&#39;s default note applies (\&quot;Widget backgrounds to be white whenever possible.\&quot;); an empty string means none. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

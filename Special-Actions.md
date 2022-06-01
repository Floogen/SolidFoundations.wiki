`SpecialAction` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`ConditionalActions` | `false` | ... | `N/A`
`Dialogue` | `false` | ... | `N/A`
`DialogueWithChoices` | `false` | ... | `N/A`
`Message` | `false` | ... | `N/A`
`ModifyFlags` | `false` | ... | `N/A`
`ModifyInventory` | `false` | ... | `N/A`
`OpenShop` | `false` | ... | `N/A`
`Warp` | `false` | ... | `N/A`
`Condition` | `false` | ... | `N/A`
`ModDataFlags` | `false` | ... | `N/A`

&nbsp;
## Usage
This property is unique to Solid Foundations, allowing for special behaviors when used with the following building properties:
Property | Description
------------ | -------------
`ActionTile` <sup>[1](#backported)</sup> | [See this page for details](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#ActionTiles).
`DefaultSpecialAction` <sup>[2](#extendedFeature)</sup> | The default `SpecialAction` if the clicked tile isn't in `ActionTiles`.
`DefaultSpecialEventAction` <sup>[2](#extendedFeature)</sup> | The default `SpecialAction` if the walked on tile isn't in `EventTiles`.
`EventTiles` <sup>[2](#extendedFeature)</sup> | [See this page for details](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#EventTiles).

1. <a name="backported"> This property is backported from Stardew Valley v1.6 and is [forward compatible](https://github.com/Floogen/SolidFoundations/wiki/Forward-Compatibility).

    a. Backported custom building features can be read about on the [official Stardew Valley wiki](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_buildings).
2. <a name="extendedFeature"> This property is provided by Solid Foundations.
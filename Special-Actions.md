`SpecialAction` has the following properties:
Property | Required | Description
------------ | ------------- | -------------
`ConditionalActions` | `false` | A list of `SpecialAction` which executes the first one that is true for their `Condition` and `ModDataFlags`.
`Dialogue` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Dialogue)
`DialogueWithChoices` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#DialogueWithChoices)
`Message` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Message)
`ModifyFlags` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#ModifyFlags)
`ModifyInventory` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#ModifyInventory)
`OpenShop` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#OpenShop)
`Warp` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Warp)
`Condition` | `false` | A [game state query](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Game_state_queries) which determines if the frame will be played or skipped.
`ModDataFlags` | `false` | A list of arbitrary flags to check for. If any fail to match, the frame will be skipped<br/>[See this section for details](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property#ModDataFlags).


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


&nbsp;
# Details
## Dialogue
`Dialogue` accepts the following properties:
Property | Description
------------ | -------------
`Text` | Accepts a [tokenizable string](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Tokenizable_string_format) to display.
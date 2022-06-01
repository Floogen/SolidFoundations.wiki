This property consists of a list of rules which define how to process input items and output converted items into invetories defined by the [Chests](https://github.com/Floogen/SolidFoundations/wiki/Chests-Property) property.

**Note:** By default (without using `MinutesPerConversion`), items are converted at the start of each game day.

`ItemConversions` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`RequiredTags` <sup>[1](#backported)</sup> | `true` | A list of [context tags](https://stardewvalleywiki.com/Modding:Items#Context_tags) that the input item must have to be accepted.  | `N/A`
`SourceChest` <sup>[1](#backported)</sup> | `true` | The name of the inventory defined in `Chests` to take input items. | `N/A`
`DestinationChest` <sup>[1](#backported)</sup> | `true` | The name of the inventory defined in `Chests` to store output items. | `N/A`
`ProducedItems` <sup>[1](#backported)</sup> | `true` | The output items produced when an input item is converted.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/ItemConversions-Property#ProducedItems) | `N/A`
`RequiredCount` <sup>[1](#backported)</sup> | `false` | The number of the input item to consume. | `1`
`MaxDailyConversions` <sup>[1](#backported)</sup> | `false` | The maximum number of the input item which can be processed each day.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/ItemConversions-Property#MaxDailyConversions) | `1`


1. <a name="backported"> This property is backported from Stardew Valley v1.6 and is [forward compatible](https://github.com/Floogen/SolidFoundations/wiki/Forward-Compatibility).

    a. Backported custom building features can be read about on the [official Stardew Valley wiki](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_buildings).
2. <a name="extendedFeature"> This backported property contains features that are extended by Solid Foundations.

&nbsp;
## ProducedItems
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`ItemID` <sup>[1](#backported)</sup> | `true` | An [object id](https://stardewcommunitywiki.com/Modding:Object_data) or [qualified item id](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_items).  | `N/A`
`MinCount` <sup>[1](#backported)</sup> | `true` | The minimum of the item to produce. | `0`
`MaxCount` <sup>[1](#backported)</sup> | `true` | The maximum of the item to produce. | `0`
`Chance` <sup>[1](#backported)</sup> | `false` | The probability that the item will be produced, as a value between 0.0 (never drops) and 1.0 (always drops). | `1.0`
`Condition`<sup>[1](#backported)</sup> | `false` | A [game state query](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Game_state_queries) which determines if the output should be created. Defaults to always available. | `N/A`
`Quality` <sup>[2](#extendedFeature)</sup> | `false` | Determines the "star" value of the item and can be one of the following values:<br/>- 0 (no star)<br/>- 1 (silver)<br/>- 2 (gold)<br/>- 4 (iridium) | `0`

1. <a name="backported"> This property is backported from Stardew Valley v1.6 and is [forward compatible](https://github.com/Floogen/SolidFoundations/wiki/Forward-Compatibility).

    a. Backported custom building features can be read about on the [official Stardew Valley wiki](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_buildings).
2. <a name="extendedFeature"> This backported property contains features that are extended by Solid Foundations.


## MaxDailyConversions
The maximum number of the input item which can be processed each day.

Each conversion rule has its own individual maximum. For example, you can have one rule that converts 2 items per day and another that converts 5 per day (for a total of 7 items converted daily).

**Note:** You can set this to -1 to allow unlimited conversions.
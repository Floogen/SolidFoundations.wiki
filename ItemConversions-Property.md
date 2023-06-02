This property consists of a list of rules which define how to process input items and output converted items into inventories defined by the [Chests](https://github.com/Floogen/SolidFoundations/wiki/Chests-Property) property.

Input items can be filtered via `RequiredTags` with context tags and further filtered by using the [InputFilter](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#InputFilters) property.

**Note:** By default (without using `MinutesPerConversion`), items are converted at the start of each game day.

`ItemConversions` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`RequiredTags` <sup>[1](#backported)</sup> | `true` | A list of [context tags](https://stardewvalleywiki.com/Modding:Items#Context_tags) that the input item must have to be accepted.  | `N/A`
`SourceChest` <sup>[1](#backported)</sup> | `true` | The name of the inventory defined in `Chests` to take input items. | `N/A`
`DestinationChest` <sup>[1](#backported)</sup> | `true` | The name of the inventory defined in `Chests` to store output items. | `N/A`
`ProducedItems` <sup>[1](#backported)</sup> | `true` | The output items produced when an input item is converted.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/ItemConversions-Property#ProducedItems) | `N/A`
`RequiredCount` <sup>[1](#backported)</sup> | `false` | The number of the input item to consume. | `1`
`MaxDailyConversions`<sup>[2](#backported)</sup> | `false` | The maximum number of the input item which can be processed each day.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/ItemConversions-Property#MaxDailyConversions) | `1`
`MinutesPerConversion`<sup>[2](#extendedFeature)</sup> | `false` | If given, this will be processed every X in-game minutes (in intervals of 10).<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/ItemConversions-Property#MinutesPerConversion) | `-1`
`RefreshMaxDailyConversions`<sup>[2](#extendedFeature)</sup> | `false` | If true, this `ItemConversions` will refresh once `MaxDailyConversions` has been reached.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/ItemConversions-Property#RefreshMaxDailyConversions) | `false`



1. <a name="backported"> This property is backported from Stardew Valley v1.6 and is [forward compatible](https://github.com/Floogen/SolidFoundations/wiki/Forward-Compatibility).

    a. Backported custom building features can be read about on the [official Stardew Valley wiki](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_buildings).
2. <a name="extendedFeature"> This backported property contains features that are extended by Solid Foundations.


Example usage (converts 1 [Iron Ore](https://stardewvalleywiki.com/Iron_Ore) into 1 to 5 [Iron Bars](https://stardewvalleywiki.com/Iron_Bar) up to 10 times every 20 in-game minutes):
```jsonc
{
  "Name": "Forge",
  "Description": "...",
  "DrawShadow": false,

  "SourceRect": "0 0 160 160",
  "Size": {
    "X": 10,
    "Y": 10
  },
  "SortTileOffset": 10,

  "ActionTiles": [
    {
      "Tile": {
        "X": 4,
        "Y": 3
      },
      "Action": "BuildingChest Input"
    },
    {
      "Tile": {
        "X": 5,
        "Y": 3
      },
      "Action": "BuildingChest Output"
    }
  ],
  "Chests": [
    {
      "Name": "Input",
      "Type": "Load",
      "Sound": "Ship",
      "InvalidItemMessage": "The forge can't process this.",
      "InvalidCountMessage": "You don't have the minimum required amount for this to be processed.",
      "ChestFullMessage": "The forge is full.",
      "DisplayTile": "-1, -1",
      "DisplayHeight": 0.0
    },
    {
      "Name": "Output",
      "Type": "Collect",
      "Sound": null,
      "InvalidItemMessage": null,
      "InvalidCountMessage": null,
      "ChestFullMessage": null,
      "DisplayTile": "4.4, 3.5",
      "DisplayHeight": 1.5
    }
  ],
  "ItemConversions": [
    {
      "RequiredTags": [
        "id_o_380"
      ],
      "RequiredCount": 1,
      "MaxDailyConversions": 10,
      "MinutesPerConversion": 20,
      "RefreshMaxDailyConversions": true,
      "SourceChest": "Input",
      "DestinationChest": "Output",
      "ProducedItems": [
        {
          "ItemID": "335",
          "MinCount": 1,
          "MaxCount": 5,
          "Chance": 1.0,
          "Condition": null
        }
      ]
    }
  ]
}
```

&nbsp;
## ProducedItems
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`ItemID` <sup>[1](#backported)</sup> | `true` | An [object id](https://stardewcommunitywiki.com/Modding:Object_data) or [qualified item id](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_items).<br/>This supports [Json Asset](https://www.nexusmods.com/stardewvalley/mods/1720) objects IDs.  | `N/A`
`MinCount` <sup>[1](#backported)</sup> | `true` | The minimum of the item to produce. | `0`
`MaxCount` <sup>[1](#backported)</sup> | `true` | The maximum of the item to produce. | `0`
`AddPrice` <sup>[1](#extendedFeature)</sup> | `false` | The flat number to increase (or decrease, if given a negative number) the price of the product. | `0`
`Chance` <sup>[1](#backported)</sup> | `false` | The probability that the item will be produced, as a value between 0.0 (never drops) and 1.0 (always drops). | `1.0`
`Condition`<sup>[1](#backported)</sup> | `false` | A [game state query](https://github.com/Floogen/SolidFoundations/wiki/Game-State-Queries) which determines if the output should be created. Defaults to always available. | `N/A`
`MultiplyPrice`<sup>[2](#extendedFeature)</sup> | `false` | The factor to multiply the product's price by. | `1.0`
`ModDataFlags`<sup>[2](#extendedFeature)</sup> | `false` | A list of arbitrary building flags to check for. If any fail to match, the output will be skipped.<br/>[See this section for details](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property#ModDataFlags). | `N/A`
`PreserveType` <sup>[2](#extendedFeature)</sup> | `false` | The product's preserved item type, if applicable.<br/>The valid values are `Jelly`, `Juice`, `Pickle`, `Roe` or `AgedRoe`, and `Wine`.<br/><br/>Must be used with `PreserveID`. | `N/A`
`PreserveID` <sup>[2](#extendedFeature)</sup> | `false` | The unqualified item id to use as the preserve.<br/>For example, using Blueberry's id `258` will produce [Blueberry Wine](https://stardewvalleywiki.com/Wine).<br/><br/>You can use `DROP_IN` instead of an id to automatically detect the id, based on which input item (fruit, vegetable or roe) it finds first within `RequiredTags`. | `N/A`
`Quality` <sup>[2](#extendedFeature)</sup> | `false` | Determines the "star" value of the item and can be one of the following values:<br/>0 (no star)<br/>1 (silver)<br/>2 (gold)<br/>4 (iridium) | `0`

1. <a name="backported"> This property is backported from Stardew Valley v1.6 and is [forward compatible](https://github.com/Floogen/SolidFoundations/wiki/Forward-Compatibility).

    a. Backported custom building features can be read about on the [official Stardew Valley wiki](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_buildings).
2. <a name="extendedFeature"> This backported property contains features that are extended by Solid Foundations.


### Preserves Pricing
If using the `PreserveType` property, the output product will by default use the `PreserveID` item's price. This can be modified with the `AddPrice` and `MultiplyPrice` properties.


## MaxDailyConversions
The maximum number of the input item which can be processed each day.

Each conversion rule has its own individual maximum. For example, you can have one rule that converts 2 items per day and another that converts 5 per day (for a total of 7 items converted daily).

**Note:** You can set this to -1 to allow unlimited conversions.


## MinutesPerConversion
The number of in-game minutes required for the `ItemConversions` rule to be processed.

Can optionally be paired with `RefreshMaxDailyConversions` to allow for vanilla machine-like behavior (like the [Charcoal Kiln](https://stardewvalleywiki.com/Charcoal_Kiln)).

If `RefreshMaxDailyConversions` isn't used, the machine will process inputs until `MaxDailyConversions` is reached. Once the limit is hit, the rule won't resume until the next day.

For example, this converts 1 [Iron Ore](https://stardewvalleywiki.com/Iron_Ore) into 1 [Iron Bar](https://stardewvalleywiki.com/Iron_Bar) every 20 in-game minutes and won't resume (until the next day) after it has been processed 5 times:
```jsonc
{
  ...
  "ItemConversions": [
    {
      "RequiredTags": [
        "id_o_380"
      ],
      "RequiredCount": 1,
      "MaxDailyConversions": 5,
      "MinutesPerConversion": 20,
      "RefreshMaxDailyConversions": false,
      "SourceChest": "Input",
      "DestinationChest": "Output",
      "ProducedItems": [
        {
          "ItemID": "335",
          "MinCount": 1,
          "MaxCount": 1,
          "Chance": 1.0,
          "Condition": null
        }
      ]
    },
    {
      "RequiredTags": [
        "id_o_771"
      ],
      "RequiredCount": 1,
      "MaxDailyConversions": 10,
      "MinutesPerConversion": 10,
      "RefreshMaxDailyConversions": true,
      "SourceChest": "Input",
      "DestinationChest": "Output",
      "ProducedItems": [
        {
          "ItemID": "(O)ExampleAuthor.Objects.TestObject", // This is a JSON Asset object
          "MinCount": 1,
          "MaxCount": 1,
          "Chance": 1.0,
          "Condition": null
        }
      ]
    }
  ]
}
```

If `MaxDailyConversions` is set to -1 and `MinutesPerConversion` is used, then every interval of `MinutesPerConversion` will result in all the input being processed.

**Note:** As the in-game time updates in a 10 minute interval, the given value for `MinutesPerConversion` should be an interval of 10.

**Additional Note:** By default, this property is disabled by setting the value -1.


## RefreshMaxDailyConversions
Refreshes the `ItemConversions` rule once `MaxDailyConversions` has been reached.

This property is useful when paired with `MinutesPerConversion`, as it is allows for machine-like behavior in that it can produce items continiously throughout the day (rather than just at the start of the day).

**Note:** `RefreshMaxDailyConversions` does nothing if `MaxDailyConversions` is set to -1.
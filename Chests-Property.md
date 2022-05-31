Chests have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Name` | `true` | The name of the chest, to be used by [ItemConversion](https://github.com/Floogen/SolidFoundations/wiki/ItemConversions-Property).<br/>Must be unique against other chests for this building. | `N/A`
`Type` | `true` | Determines the behavior of the chest. See [Chest Types](https://github.com/Floogen/SolidFoundations/wiki/Chests-Property#Chest-Types) below. | `N/A`
`Sound` | `false` | The sound to play once when the player clicks the chest.  | `N/A`
`InvalidItemMessage` | `false` | A [tokenizable string](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Tokenizable_string_format) when attempting to add an unsupported item. | `N/A`
`InvalidCountMessage` | `false` | A [tokenizable string](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Tokenizable_string_format) when attempting to add an insufficient amount. | `N/A`
`ChestFullMessage` | `false` | A [tokenizable string](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Tokenizable_string_format) when attempting to add to a full chest. | `N/A`
`DisplayTile` | `false` | Displays a "item ready to collet" bubble at the given tile. Does not display if the value isn't given.  | `-1.0, -1.0`
`DisplayHeight` | `false` | Adjusts the height of the `DisplayTile`. | `0.0`

## Chest Types
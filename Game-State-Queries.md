Game state queries are a [backported feature from Stardew Valley v1.6](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Game_state_queries) which allow for a vanilla way to test various conditions of the game.

Solid Foundations provides hooks into the backported game state queries for certain properties, such as the custom building's [BuildCondition](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties) or [DrawLayer](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property), allowing mod authors to implement special behaviors depending on select game's current state. Game statue queries can also be used in conjunction with the framework's [ModDataFlags](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property#ModDataFlags) (where applicable), allowing for additional logic checks.

The framework also adds some additional custom queries, in addition to the vanilla game state queries, which can be seen below.

## Vanilla Game State Queries
See the [official wiki for a full list](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Game_state_queries) of the default game state queries.

### A Note On Case-Sensitivity
Many arguments for the game state queries (vanilla or otherwise) are **case-sensitive**.

For example, with the `<player>` argument, using `"ANY"` or `"any"` instead of the correct value of `"Any"` will result in the check failing.

## Solid Foundation's Game State Queries
Solid Foundation adds the following custom game state queries, in addition to the backported vanilla queries.

### IS_PLAYER_HOLDING_ITEM
This query will return `true` if the specified [player](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Target_player) is holding the given unqualified item id (e.g. 112 for the Rusty Cog) with the optional quantity (default 1).

Query structure:
`IS_PLAYER_HOLDING_ITEM <player> <item_id> [minimum_count]`

### IS_PLAYER_HOLDING_ANYTHING
This query will return `true` if the specified [player](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Target_player) is holding any non-tool object.

Query structure:
`IS_PLAYER_HOLDING_ANYTHING <player>`

### IS_PLAYER_HOLDING_TOOL
This query will return `true` if the specified [player](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Target_player) is holding any tool object.

Query structure:
`IS_PLAYER_HOLDING_TOOL <player>`
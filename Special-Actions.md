`SpecialAction` has the following properties:
Property | Required | Description
------------ | ------------- | -------------
`Broadcast` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Broadcast).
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
`ResponseAction` <sup>[2](#extendedFeature)</sup> | [See this section for details](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#ResponseAction).

1. <a name="backported"> This property is backported from Stardew Valley v1.6 and is [forward compatible](https://github.com/Floogen/SolidFoundations/wiki/Forward-Compatibility).

    a. Backported custom building features can be read about on the [official Stardew Valley wiki](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_buildings).
2. <a name="extendedFeature"> This property is provided by Solid Foundations.


&nbsp;
# Details
## Broadcast
Broadcasts a message to any SMAPI mod hooked into the Solid Foundation's `BroadcastSpecialActionTriggered` [API event](https://github.com/Floogen/SolidFoundations/wiki/Solid-Foundations-API).

`Broadcast` accepts the following **optional** properties:
Property | Description
------------ | -------------
`Message` | An arbitrary string value to be sent to any hooked-in SMAPI mods.
`SpecialAction` | An optional [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions) to execute.

Example usage:
```jsonc
{
...
  "Broadcast": {
    "Message": "Arbitrary text here!"
  }
}
```


## Dialogue
Displays simple message according to the given `Text` property.

`Dialogue` accepts the following properties:
Property | Description
------------ | -------------
`Text` | Accepts a [tokenizable string](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Tokenizable_string_format) to display.
`SpecialAction` | An optional [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions) to execute.

Example usage:
```jsonc
{
...
  "Dialogue": {
    "Text": "[LocalizedText Strings\\StringsFromCSFiles:ShopMenu.cs.11488] This is raw text"
  }
}
```


## DialogueWithChoices
Displays a question with a list of `ResponseAction` that the user can pick from.

`DialogueWithChoices` accepts the following properties:
Property | Description | Default
------------ | ------------- | -------------
`Question` | Accepts a [tokenizable string](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Tokenizable_string_format) to display. | `N/A`
`Responses` | A list of `ResponseAction` to offer to the player. | `N/A`
`ShuffleResponseOrder` | If true, will arbitrarily shuffle the order of the responses.<br/>Otherwise the order will be how they are listed in `Responses`. | `false`

### ResponseAction
`ResponseAction` accepts the following properties:
Property | Description
------------ | -------------
`Text` | Accepts a [tokenizable string](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Tokenizable_string_format) to display.
`SpecialAction` | An optional [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions) to execute.

Example usage:
```jsonc
{
...
  "DialogueWithChoices": {
    "ShuffleResponseOrder": true,
    "Question": "Which is correct?",
    "Responses": [
      {
        "Text": "This is correct!",
        "SpecialAction": {
          "ModifyFlags": [
            {
              "Name": "AttemptedTest",
              "Type": "Temporary",
              "Operation": "Add"
            },
            {
              "Name": "PassedTest",
              "Type": "Temporary",
              "Operation": "Add"
            }
          ],
          "Dialogue": {
            "Text": "Well done!"
          },
          "ModifyInventory": {
            "ItemId": 268,
            "Quantity": 5,
            "Quality": 2,
            "Operation": "Add"
          }
        }
      },
      {
        "Text": "This isn't correct!",
        "SpecialAction": {
          "Dialogue": {
            "Text": "Hm, that isn't right. Try again tomorrow!"
          },
          "ModifyFlags": [
            {
              "Name": "AttemptedTest",
              "Type": "Temporary",
              "Operation": "Add"
            }
          ]
        }
      },
      {
        "Text": "This is also not correct...",
        "SpecialAction": {
          "Dialogue": {
            "Text": "Hm, that isn't right. Try again tomorrow!"
          },
          "ModifyFlags": [
            {
              "Name": "AttemptedTest",
              "Type": "Temporary",
              "Operation": "Add"
            }
          ]
        }
      }
    ]
  },
  "ModDataFlags": [
    "!AttemptedTest"
  ]
}
```


## Message
Displays a message with an icon, similar to what appears when picking up an item.

`Message` accepts the following properties:
Property | Description
------------ | -------------
`Text` | Accepts a [tokenizable string](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Tokenizable_string_format) to display.
`Icon` | The `MessageType` to display before the message.
`SpecialAction` | An optional [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions) to execute.

### MessageType
`MessageType` can be one of the following options:
Name | Description
------------ | -------------
`Achievement` | Displays a golden star.
`Quest` | Displays a gold "!" symbol.
`Error` | Displays a red "X" symbol.
`Stamina` | Displays a green "+" symbol.
`Health` | Displays a red "+" symbol.


## ModifyFlags
Accepts a list of `ModifyModDataAction`.

`ModifyModDataAction` accepts the following properties:
Property | Description
------------ | -------------
`Name` | The arbitrary name of the flag to change.
`Type` | Can either be `Temporary` (removed at the start of the day) or `Permanent` (kept until removed).<br/>Only used with `Operation.Add`
`Operation` | Can either be `Add` (to add the flag) or `Remove` (to remove the flag).

Example usage:
```jsonc
{
...
  "SpecialAction": {
    "ModifyFlags": [
      {
        "Name": "AttemptedTest",
        "Type": "Temporary",
        "Operation": "Add"
      },
      {
        "Name": "FailedTest",
        "Type": "Permanent",
        "Operation": "Remove"
      }
    ],
    "Dialogue": {
      "Text": "Well done!"
    }
  }
}
```

## ModifyInventory
Can give or take items to the player who triggers the `SpecialAction`.

`ModifyInventory` accepts the following properties:
Property | Description | Default
------------ | ------------- | -------------
`ItemId` | An [object id](https://stardewcommunitywiki.com/Modding:Object_data) or [qualified item id](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_items). | `N/A`
`MinCount` | The minimum of the item to produce. | `1`
`MaxCount` | The maximum of the item to produce. | `1`
`Quantity` | Determines the amount of the item to give or take.<br/>Overrides `MinCount` and `MaxCount` if given. | `0`
`Quality` | Determines the "star" value of the item and can be one of the following values:<br/>0 (no star)<br/>1 (silver)<br/>2 (gold)<br/>4 (iridium) | `0`
`Operation` | Can either be `Add` (to add the item) or `Remove` (to remove the item). | `Add`
`SpecialAction` | An optional [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions) to execute. | `N/A`

Example usage (adds 1 to 5 gold quality [Starfruits](https://stardewvalleywiki.com/Starfruit)):
```jsonc
{
...
  "SpecialAction": {
    "ModifyInventory": {
      "ItemId": 268,
      "MinCount": 1,
      "MinCount": 5,
      "Quality": 2,
      "Operation": "Add"
    },
    "ModifyFlags": [
      {
        "Name": "AttemptedTest",
        "Type": "Temporary",
        "Operation": "Add"
      },
      {
        "Name": "PassedTest",
        "Type": "Temporary",
        "Operation": "Add"
      }
    ]
  }
}
```


## OpenShop
Open a vanilla or [Shop Tile Framework](https://www.nexusmods.com/stardewvalley/mods/5005) store (the latter requires STF be installed).

`OpenShop` accepts the following properties:
Property | Description | Default
------------ | ------------- | -------------
`Name` | The name of the shop to open.<br/>[See this section for a list of vanilla shop names](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Vanilla-Shop-Names) | `N/A`
`Type` | Can either be `Vanilla` (for vanilla shops) or `STF` (for Shop Tile Framework shops).  | `Vanilla`
`SpecialAction` | An optional [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions) to execute. | `N/A`


### Vanilla Shop Names
Name | Description
------------ | -------------
`ClintShop` | ...
`DesertTrader` | ...
`DwarfShop` | ...
`Geodes` | Opens up Clint's Geodes cracking menu.
`GusShop` | ...
`HarveyShop` | ...
`ItemRecovery` | Opens the item recovery menu.
`KrobusShop` | ...
`MarlonShop` | ...
`MarnieShop` | ...
`PierreShop` | ...
`QiShop` | ...
`SandyShop` | ...
`RobinShop` | ...
`TravellingMerchant` | ...
`ToolUpgrades` | Opens Clint's tool upgrade menu.
`WillyShop` | ...

Example usage (opens the `DwarfShop`):
```jsonc
{
...
  "SpecialAction": {
    "OpenShop": {
      "Name": "DwarfShop",
      "Type": "Vanilla"
    }
  }
}
```


## Warp
Teleports the player who triggers the `SpecialAction`.

`OpenShop` accepts the following properties:
Property | Description | Default
------------ | ------------- | -------------
`Map` | The name of map to warp to. | `N/A`
`DestinationTile` | The tile to warp to.  | `0, 0`
`FacingDirection` | The direction the player will face after warping.  | `1`
`SpecialAction` | An optional [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions) to execute. | `N/A`

Example usage (teleports the player to the Mountain):
```jsonc
{
...
  "Warp": {
    "Map": "Mountain",
    "DestinationTile": {
      "X": 99,
      "Y": 27
    }
  },
  "SpecialAction": {
    "ModifyFlags": [
      {
        "Name": "PassedTest",
        "Operation": "Remove"
      }
    ]
  }
}
```
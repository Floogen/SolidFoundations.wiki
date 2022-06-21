`SpecialAction` has the following properties:
Property | Required | Description
------------ | ------------- | -------------
`Broadcast` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Broadcast).
`ConditionalActions` | `false` | A list of `SpecialActions` which executes the first one that is true for their `Condition` and `ModDataFlags`.
`Dialogue` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Dialogue)
`DialogueWithChoices` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#DialogueWithChoices)
`Fade` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Fade)
`Message` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Message)
`ModifyBuff` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#ModifyBuff)
`ModifyFlags` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#ModifyFlags)
`ModifyInventory` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#ModifyInventory)
`ModifyMailFlags` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#ModifyMailFlags)
`OpenShop` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#OpenShop)
`PlaySound` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#PlaySound)
`UseChest` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#UseChest)
`Warp` | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Warp)
`Condition` | `false` | A [game state query](https://github.com/Floogen/SolidFoundations/wiki/Game-State-Queries) which determines if the frame will be played or skipped.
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

`Broadcast` accepts the following **optional** property:
Property | Description
------------ | -------------
`Message` | An arbitrary string value to be sent to any hooked-in SMAPI mods.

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
Displays a series of text according to the given `Text` property.

`Dialogue` accepts the following properties:
Property | Description
------------ | -------------
`Text` | Accepts a list of [tokenizable string](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Tokenizable_string_format) to display.
`ActionAfterDialogue` | Optional [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions) to execute after the dialogue box closes.

Example usage:
```jsonc
{
...
  "Dialogue": {
    "Text": [ "[LocalizedText Strings\\StringsFromCSFiles:ShopMenu.cs.11488] This is raw text" ]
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
`SpecialAction` | Optional [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions) to execute.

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


## Fade
Fades the player's screen, similar to when teleporting or walking to a different location.

`Fade` accepts the following properties:
Property | Description | Default
------------ | ------------- | -------------
`Speed` | The speed at which to fade the screen. | `0.02`
`ActionAfterFade` | The [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions) to execute after the screen fades. | `N/A`


## Message
Displays a message with an icon, similar to what appears when picking up an item.

`Message` accepts the following properties:
Property | Description
------------ | -------------
`Text` | Accepts a [tokenizable string](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Tokenizable_string_format) to display.
`Icon` | The `MessageType` to display before the message.

### MessageType
`MessageType` can be one of the following options:
Name | Description
------------ | -------------
`Achievement` | Displays a golden star.
`Quest` | Displays a gold "!" symbol.
`Error` | Displays a red "X" symbol.
`Stamina` | Displays a green "+" symbol.
`Health` | Displays a red "+" symbol.


## ModifyBuff
Adds a buff (and optional sub-buffs) to the player.

`ModifyBuff` accepts the following properties:
Property | Description | Default
------------ | ------------- | -------------
`Buff` | Accepts a `BuffType` to use as the base buff. | `N/A`
`Description` | The optional description to display. | `N/A`
`DurationInMilliseconds` | The amount of milliseconds for the buff to last for. | `1000`
`Glow` | The optional color to overlay on the player while the buff is active. | `{R: 255, G: 255, B: 255, A: 255}`
`Level` | The amount of levels to give for the buff. | `1`
`SubBuffs` | A list of `ModifyBuff` to apply in addition to the base `Buff`.<br/><br/>**Note:** Only `Buff` and `Level` are used for sub-buffs. | `N/A`


### BuffType
`BuffType` can be one of the following options:
Name | Description
------------ | -------------
`Farming` | Affects the farming skill.
`Fishing` | Affects the fishing skill.
`Mining` | Affects the mining skill.
`Luck` | Affects the luck skill.
`Foraging` | Affects the foraging skill.
`Stamina` | Affects the player's maximum stamina.
`MagneticRadius` | Affects the how far away players gather items.
`Speed` | Affects the player's speed.
`Defense` | Affects the player's defense.
`Attack` | Affects the player's attack.
`Frozen` | Freezes the player in place and display a frozen sprite.
`YobaBlessing` | Makes the player temporarily invincible.
`Nauseous` | Makes the player temporarily unable to eat or drink.
`Darkness` | Darkens the player's screen.

Example usage:
```jsonc
{
...
  "DefaultSpecialEventAction": {
    "ModifyBuff": {
      "Buff": "Speed",
      "Description": "The music makes your feet move with swiftness.",
      "Level": 5,
      "DurationInMilliseconds": 5000,
      "Glow": {
        "R": 50,
        "G": 120,
        "B": 50
      },
      "SubBuffs": [
        {
          "Buff": "Attack",
          "Level": 2
        }
      ]
    }
  }
}
```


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

**Note:** `ModifyFlags` is always executed first, if paired with other `SpecialActions`.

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

## ModifyMailFlags
Accepts a list of `ModifyMailFlagAction`.

These flags differ from `ModifyFlags`, as they utilize the game's [mail flags system](https://stardewvalleywiki.com/Modding:Mail_data#Mail_flag).

`ModifyMailFlagAction` accepts the following properties:
Property | Description
------------ | -------------
`Name` | The arbitrary name of the mail flag to change.
`Operation` | Can either be `Add` (to add the mail flag) or `Remove` (to remove the mail flag).

Example usage:
```jsonc
{
...
  "SpecialAction": {
    "ModifyMailFlags": [
      {
        "Name": "TestMailFlag",
        "Operation": "Add"
      },
      {
        "Name": "RemoveThisMailFlag",
        "Operation": "Remove"
      }
    ],
    "Dialogue": {
      "Text": "Well done!"
    }
  }
}
```

**Note:** `ModifyMailFlags` is always executed first (second to `ModifyFlags`), if paired with other `SpecialActions`.


## OpenShop
Open a vanilla or [Shop Tile Framework](https://www.nexusmods.com/stardewvalley/mods/5005) store (the latter requires STF be installed).

`OpenShop` accepts the following properties:
Property | Description | Default
------------ | ------------- | -------------
`Name` | The name of the shop to open.<br/>[See this section for a list of vanilla shop names](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Vanilla-Shop-Names) | `N/A`
`Type` | Can either be `Vanilla` (for vanilla shops) or `STF` (for Shop Tile Framework shops).  | `Vanilla`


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


## PlaySound
Plays a specified sound, with optional pitching.

See the [fan-maintained sound ID bank](https://docs.google.com/spreadsheets/d/1CpDrw23peQiq-C7F2FjYOMePaYe0Rc9BwQsj3h6sjyo/edit#gid=239695361) for an incomplete list of sound names.

`PlaySound` accepts the following properties:
Property | Description | Default
------------ | ------------- | -------------
`Sound` | The name of the sound to play. | `N/A`
`Pitch` | The optional value to pitch the sound at. | `-1`
`MinPitchRandomness` | The optional minimum value to randomize the given pitch. | `0`
`MaxPitchRandomness` | The optional maximum value to randomize the given pitch. | `0`
`Volume` | A decimal value between `0.0` to `1.0`, which modifies how audible the sound is. | `1.0`
`AmbientSettings` | If given, enables the ambient sound logic to only plays sound near the given building / tile. | `N/A`


### AmbientSettings
`AmbientSettings` can be one of the following options:
Name | Description | Default
------------ | ------------- | -------------
`Source` | The tile from where the sound should originate from. | `0, 0`
`MaxDistance` | The maximum distance (in pixels) that the sound can be heard from.<br/>To get the distance in pixels from tiles, simply multiply the number of tiles by 16 (e.g. a value of `512` can be heard roughly 8 tiles away). | `1024`

Example usage (plays the sound `crystal`):
```jsonc
{
...
  "SpecialAction": {
    "PlaySound": {
      "Sound": "crystal",
      "Pitch": 1000,
      "MinPitchRandomness": -500,
      "MaxPitchRandomness": 500,
      "Volume": 0.8,
      "AmbientSettings": {
        "Source": "0, 0",
        "MaxDistance": 1024
      }
    },
    "ModifyFlags": [
      {
        "Name": "PlayerNearby",
        "Type": "Temporary",
        "Operation": "Add"
      }
    ]
  }
}
```


## UseChest
Opens, attempts to load the held item or collect from a chest with the given name.

`UseChest` accepts the following properties:
Property | Description | Default
------------ | ------------- | -------------
`Name` | The name of the chest, which needs to be defined under the [Chests](https://github.com/Floogen/SolidFoundations/wiki/Chests-Property) property. | `N/A`


Example usage (collects items from the chest with the name of `Output`):
```jsonc
{
...
  "SpecialAction": {
    "UseChest": {
      "Name": "Output"
    }
  }
}
```


## Warp
Teleports the player who triggers the `SpecialAction`.

`Warp` accepts the following properties:
Property | Description | Default
------------ | ------------- | -------------
`Map` | The name of map to warp to. | `N/A`
`DestinationTile` | The tile to warp to.  | `0, 0`
`FacingDirection` | The direction the player will face after warping.  | `1`
`IsMagic` | If `true`, the magic warp animation will play before teleporting.  | `false`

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
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Name` <sup>[1](#backported)</sup> | `true` | Name of the building, which **can** contain spaces. | `N/A`
`Description` <sup>[1](#backported)</sup> | `true` | The description of the building. | `N/A`
`Size` <sup>[1](#backported)</sup> | `true` | The "physical" dimensions of the building, measured in tiles. | `N/A`
`Id` <sup>[1](#backported)</sup> | `true`<sup>[4](#idNote)</sup> | The ID of the building, which **must not** contain spaces and **must be unique** across all SF packs.<br/>**Required** if using translations.<br/><br/>If not given, the framework will automatically set it like so:<br/> `PACK.UNIQUE.ID_BuildingNameNoSpaces`. | `N/A`
`SourceRect` <sup>[1](#backported)</sup> | `true`<sup>[2](#optionallyRequired)</sup> | The building's base texture in pixels, given in the form "x y width height" (e.g. "0 0 112 128"). | The size of `building.png`
`ActionTiles` <sup>[1](#backported)</sup> <sup>[3](#extendedFeature)</sup>  | `false` | A list of tiles which the player can click to trigger an `Action` map tile property or a [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions).<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#ActionTiles) | `N/A`
`AddMailOnBuild` <sup>[1](#backported)</sup> | `false` | A list of [letter IDs](https://stardewvalleywiki.com/Modding:Mail_data) to send to all players when the building is constructed for the first time. | `N/A`
`AdditionalTilePropertyRadius`<sup>[1](#backported)</sup> | `false` | Extends the detection radius (in tiles) when checking whether the player clicked on a tile with an `Action` or `SpecialAction`. | `0`
`AdditionalPlacementTiles`<sup>[1](#backported)</sup> | `false` | A list of tiles that will be treated as part of the building when being placed (e.g. the farmhouse uses this to make sure the stairs are clear).<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#AdditionalPlacementTiles) | `N/A`
`AllowAnimalPregnancy` <sup>[1](#backported)</sup> | `false` | Determines if animals can get pregnant and produce offspring in this building. | `false`
`AnimalDoor` <sup>[1](#backported)</sup> | `false` | The position and size of the door that animals use to enter/exit the building, if the building interior is an animal location, specified in the form "x y width height". Masured in tiles relative to the top-left corner tile. | `N/A`
`AnimalDoorCloseDuration` <sup>[1](#backported)</sup> | `false` | The duration of the close animation for the animal door, measured in milliseconds. If omitted, the door switches to the close state instantly.  | `N/A`
`AnimalDoorCloseSound` <sup>[1](#backported)</sup> | `false` | The sound which is played once each time the animal door is closed. Disabled by default. | `N/A`
`AnimalDoorOpenDuration` <sup>[1](#backported)</sup> | `false` | The duration of the open animation for the animal door, measured in milliseconds. If omitted, the door switches to the open state instantly.  | `N/A`
`AnimalDoorOpenSound` <sup>[1](#backported)</sup> | `false` | The sound which is played once each time the animal door is opened. Disabled by default. | `N/A`
`AuxiliaryHumanDoors` <sup>[3](#extendedFeature)</sup> | `false` | Accepts a list of positions that can be clicked to warp into the building interior.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#AuxiliaryHumanDoors) | `N/A`  | `0`
`BuildCondition` <sup>[1](#backported)</sup> | `false` | A comma separated [game state query](https://github.com/Floogen/SolidFoundations/wiki/Game-State-Queries) which indicates if the building should be available in the construction menu. Defaults to always available. | `N/A`
`BuildCost` <sup>[1](#backported)</sup> | `false` | The gold required to construct the building. | `0`
`BuildDays` <sup>[1](#backported)</sup> | `false` | The days required to construct the building. If using 0, the building will be built immediately. | `0`
`Builder` <sup>[1](#backported)</sup> | `false` | The NPC from whom you can request construction (either Robin or Wizard). If omitted, it won't appear in any menu.  | `Robin`
`BuildingToUpgrade` <sup>[1](#backported)</sup> | `false` | The ID of the building for which this is an upgrade, or omit to allow constructing it as a new building.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#BuildingToUpgrade) | `N/A`
`BuildMaterials` <sup>[1](#backported)</sup> | `false` | The materials required to construct the building.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#BuildMaterials) | `N/A`
`Chests` <sup>[1](#backported)</sup> | `false` | The input/output inventories that can be accessed from a tile on the building exterior.<br/>[See this page for details.](https://github.com/Floogen/SolidFoundations/wiki/Chests-Property) | `N/A`
`CollectChestTiles` <sup>[3](#extendedFeature)</sup> | `false` | A list of chest names and tiles, which can be used to "collect" items from the building.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#Chest-Tiles) | `N/A`
`CollisionMap` <sup>[1](#backported)</sup> | `false` | An ASCII text block which indicates which of the building's tiles the players can walk onto, where each character can be `X` (blocked) or `O` (passable).<br/>[See this page for details.](https://github.com/Floogen/SolidFoundations/wiki/CollisionMap-Property) | All tiles blocked
`DefaultAction` <sup>[1](#backported)</sup> | `false` | The default Action map tile property to trigger if the clicked tile isn't in `ActionTiles`. | `N/A`
`DefaultSpecialAction` | `false` | The default [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions) if the clicked tile isn't in `ActionTiles`. | `N/A`
`DefaultSpecialEventAction` | `false` | The default [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions) if the walked on tile isn't in `EventTiles`. | `N/A`
`DrawLayers` <sup>[1](#backported)</sup> <sup>[3](#extendedFeature)</sup> | `false` | A list of textures to draw over or under the base sprite of the building, which can include conditional animations.<br/>[See this page for details.](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property) | `N/A`
`DrawOffset` <sup>[1](#backported)</sup> | `false` | A pixel offset applied to the building sprite's placement in the world. | `0, 0`
`DrawShadow` <sup>[1](#backported)</sup> | `false` | If true, the building will be drawn with the vanilla shadow according to its `Size.X` property. Otherwise if false, no shadow will be drawn. | `false`
`EventTiles` | `false` | A list of tiles which the player can walk on to trigger an `Action` map tile property or a [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions).<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#EventTiles) | `N/A`
`FadeWhenBehind` <sup>[1](#backported)</sup> | `false` | If true, the building will fade partially when the player is behind it. | `true`
`HumanDoor` <sup>[1](#backported)</sup> | `false` | The position of the door that can be clicked to warp into the building interior. Measured in tiles relative to the top-left corner tile. | `N/A`
`IndoorItems` <sup>[1](#backported)</sup> | `false` | A list of items to place (in the building's interior) when construction or upgrading.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#IndoorItems) | `N/A`
`IndoorItemMoves` <sup>[1](#backported)</sup> | `false` | When this building is built as upgrade, interior items will be moved according to the given values.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#IndoorItemMoves) | `N/A`
`IndoorMap` <sup>[1](#backported)</sup> | `false` | The name of the map to load, without any file extension.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#InteriorMap) | `N/A`
`IndoorMapType` <sup>[1](#backported)</sup> | `false` | The full name of the C# location class which will manage the building's interior location.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#IndoorMapType) | `StardewValley.GameLocation`
`IndoorMapTypeAssembly` <sup>[1](#backported)</sup> | `false` | The name of the assembly (DLL) file. Must be given in when using a custom map type via `IndoorMapType`.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#IndoorMapTypeAssembly) | `Stardew Valley`
`InputFilters` <sup>[3](#extendedFeature)</sup>  | `false` | A list of filters that can restrict the items which be inputted into the building.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#InputFilters) | `N/A`
`ItemConversions` <sup>[1](#backported)</sup> <sup>[3](#extendedFeature)</sup>  | `false` | A list of rules which define how to process input items.<br/>[See this page for details.](https://github.com/Floogen/SolidFoundations/wiki/ItemConversions-Property) | `N/A`
`Lights` <sup>[3](#extendedFeature)</sup> | `false` | A list of customizable lights to display over the building.<br/>[See this page for details.](https://github.com/Floogen/SolidFoundations/wiki/Light-Property) | `N/A`
`LoadChestTiles` <sup>[3](#extendedFeature)</sup> | `false` | A list of chest names and tiles, which can be used to "load" items into the building.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#Chest-Tiles) | `N/A`
`MagicalConstruction` | `false` | Whether the building completes the construction instantly when placed. | `false`
`MaxConcurrentConversions` | `false` |  The maximum number of [ItemConversions](https://github.com/Floogen/SolidFoundations/wiki/ItemConversions-Property) to process at the same time.<br/>Use `-1` for unlimited, `0` for none or any other positive value (e.g. `2` will only allow two to run at the same time). | `-1`
`MaxOccupants` | `false` |  The maximum number of animals who can live in this building. | `20`
`Metadata` <sup>[1](#backported)</sup> | `false` | A list of custom properties applied to the building on construction, which can optionally be overridden per-skin in the Skins field. | `N/A`
`ModData` <sup>[1](#backported)</sup> | `false` | A dictionary of string to string values, which are attached when the building is constructed. | `N/A`
`NonInstancedIndoorLocation` <sup>[1](#backported)</sup> | `false` | [See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#NonInstancedIndoorLocation) | `N/A`
`PaintMasks` <sup>[3](#extendedFeature)</sup> | `false` | Accepts a list of paint mask data, to allow for custom painting of the building by the user.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#PaintMasks) | `N/A`
`SeasonOffset` <sup>[1](#backported)</sup> | `false` |  A pixel offset to apply each season. This is applied to the SourceRect position by multiplying the offset by 0 (spring), 1 (summer), 2 (fall), or 3 (winter). Default 0, so all seasons use the same source rectangle.<br/><br/>This property also affects the [DrawLayer property](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property). | `0, 0`
`Skins` <sup>[1](#backported)</sup> | `false` | A list of alternative appearances for the building, which can be selected via Robin's construction menu.<br/>[See this page for details.](https://github.com/Floogen/SolidFoundations/wiki/Skins-Properties) | `N/A`
`SortTileOffset` <sup>[1](#backported)</sup> | `false` | The Y tile offset applied when figuring out render layering (e.g. a value of 2.5 will treat the building as if it was 2.5 tiles further up the screen for the purposes of layering). | `0`
`TileProperties` <sup>[1](#backported)</sup> | `false` | The map tile properties to set.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#TileProperties) | `N/A`
`TunnelDoors` | `false` | A list of points which, if walked on, will warp the player into the building interior. Masured in tiles relative to the top-left corner tile. | `N/A`
`UpgradeSignHeight` <sup>[1](#backported)</sup> | `false` | The pixel height of the upgrade sign when Robin is building an upgrade. | `0.0`
`UpgradeSignTile` <sup>[1](#backported)</sup> | `false` | The tile position relative to the top-left corner of the building where the upgrade sign will be placed when Robin is building an upgrade, in the form "x, y". | `0, 0`
`ValidOccupantTypes` <sup>[1](#backported)</sup> | `false` | A list of building IDs whose animals to allow in this building too (e.g. [ "Barn", "Coop" ] will allow barn and coop animals). | `N/A`

1. <a name="backported"> This property is backported from Stardew Valley v1.6 and is [forward compatible](https://github.com/Floogen/SolidFoundations/wiki/Forward-Compatibility).

    a. Backported custom building features can be read about on the [official Stardew Valley wiki](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_buildings).
2. <a name="optionallyRequired"> Only required if the `building.png` contains more sprites than the building's base sprite (i.e. it contains any animations or overlays). Otherwise `SourceRect` will default to the total size of `building.png`.
3. <a name="extendedFeature"> This backported property contains features that are extended by Solid Foundations.
4. <a name="idNote"> This property is only required if needing to change `Name` for translations, as Solid Foundations will populate otherwise based on the `Name` property.


# Property Details

### ActionTiles
A list of clickable tiles that utilize the vanilla `Action` map tile properties and Solid Framework's [SpecialActions](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions).

Each tile under `ActionTiles` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Tile` | `true` | The tile location, starting from the top-left of the building. | `0, 0`
`Action` | `false` | The vanilla map tile [Action](https://stardewvalleywiki.com/Modding:Maps#Tile_properties). | `N/A`
`SpecialAction` | `false` | See [SpecialActions](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions). | `N/A`

#### Backported Actions
These `Action` properties were backported from Stardew Valley v1.6:
Action Name | Arguments | Description
------------ | ------------- | -------------
`BuildingChest` | `<chest_name>` | The chest name to open, load or collect from.

Example usage of `ActionTiles`, utilizing the vanilla `Dialogue` `Action`:
```jsonc
{
  "Name": "Action Tiles Example",
  "Description": "...",
  "Size": {
    "X": 3,
    "Y": 3
  },

  "ActionTiles": [
    {
      "Tile": {
        "X": 0,
        "Y": 0
      },
      "Action": "Dialogue Hello world!"
    },
    {
      "Tile": {
        "X": 0,
        "Y": 1
      },
      "Action": "Dialogue Test 123 test 123"
    }
  ]
}
```

### AdditionalPlacementTiles
A list of tiles that will be treated as part of the building when being placed. The farmhouse, for example, uses this to make sure the stairs are clear.

Each value under `AdditionalPlacementTiles` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Tile` | `true` | The tile location, starting from the top-left of the building. | `0, 0`

Example usage:
```jsonc
{
  "Name": "Striped Tent",
  "Description": "A striped tent. Can be used to store things.",
  "DrawShadow": false,

  "Size": {
    "X": 6,
    "Y": 3
  },
  "CollisionMap": "XXXXXX\nXXOOXX\nXXOOXX",
  "AdditionalPlacementTiles": [
      {
        "Tile": {
          "X": 2,
          "Y": 5
        }
      },
      {
        "Tile": {
          "X": 3,
          "Y": 5
        }
      }
    ],

  "IndoorMap": "StripedTent",
  "TunnelDoors": [
    {
      "X": 2,
      "Y": 2
    },
    {
      "X": 3,
      "Y": 2
    }
  ]
}
```

Example usage of `ActionTiles`, utilizing a `SpecialAction`:
```jsonc
{
  "Name": "Odd Tree",
  "Description": "...",
  "DrawShadow": false,

  "Size": {
    "X": 7,
    "Y": 3
  },
  "CollisionMap": "OOOOOOO\nOOXXXOO\nOOXXXOO",
  "ActionTiles": [
    {
      "SpecialAction": {
        "OpenShop": {
          "Name": "Dwarf",
          "Type": "Vanilla"
        }
      },
      "Tile": {
        "X": 3,
        "Y": 2
      }
    }
  ]
}
```

Example usage of `DefaultAction`, utilizing the vanilla `Dialogue` `Action`:
```jsonc
{
  "Name": "Balloon",
  "Description": "...",

  "Size": {
    "X": 6,
    "Y": 2
  },
  "DefaultAction": "Dialogue This is a buildable air balloon. Neat!"
}
```


### AuxiliaryHumanDoors
Accepts a list of positions that can be clicked to teleport the player inside.

If `HumanDoor` is defined, it will be used as the exit point when leaving the building.

If `HumanDoor` is **not** defined, then the first point in `AuxiliaryHumanDoors` will be used as the exit point.

Exmaple usage:
```jsonc
{
...
  "HumanDoor": {
    "X": 1,
    "Y": 7
  },
  "AuxiliaryHumanDoors": [
    {
      "X": 2,
      "Y": 7
    }
  ],
}
```


### BuildMaterials
A list of materials required to construct the building. Note that the given `ItemID` values must be an [object id](https://stardewcommunitywiki.com/Modding:Object_data) as [qualified ids](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_items) are not supported for `BuildMaterials` until Stardew Valley v1.6.

Each value under `BuildMaterials` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`ItemID` | `true` | The item's object id (such as 428 for [Cloth](https://stardewvalleywiki.com/Cloth)). | `N/A`
`Amount` | `true` | The amount of the item required. | `0`


Example usage:
```jsonc
{
  "Name": "Camping Tent",
  "Description": "A camping tent.",

  "BuildCost": 1000, // Cost in gold
  "BuildMaterials": [
    {
      "ItemID": 428, // This is cloth
      "Amount": 25
    },
    {
      "ItemID": 388, // This is wood
      "Amount": 25
    }
  ]
}
```


### BuildingToUpgrade
The string ID of the building for which this is an upgrade to. You can omit this property to allow constructing it as a new building (i.e not an upgrade).

For a vanilla example, the "Big Coop" building sets this to "Coop".

Example usage, which upgrades from the "Camping Tent" in the example pack:
```jsonc
{
  "Name": "Alternative Camping Tent",
  "Description": "Another camping tent.",

  "Size": {
    "X": 5,
    "Y": 3
  },

  "BuildDays": 1,
  "BuildingToUpgrade": "Camping Tent"
}
```

**Note:** You can also specify the building's ID instead, like so: `PeacefulEnd.SolidFoundations.ExamplePack_CampingTent`.


### Chest Tiles
A list of chest names and tiles to load or collect from the building.

The chest names given must be defined in the [Chests](https://github.com/Floogen/SolidFoundations/wiki/Chests-Property) property and must match their respective types (i.e. `LoadChestTiles` must use `Type.Load`).

Example usage, which places the load and collect chests on the same tiles:
```jsonc
{
  "Name": "Forge",
  "Description": "...",

  "Size": {
    "X": 10,
    "Y": 10
  },

  "LoadChestTiles": [
    {
      "Tile": {
        "X": 4,
        "Y": 3
      },
      "Name": "Input"
    },
    {
      "Tile": {
        "X": 5,
        "Y": 3
      },
      "Name": "Input"
    }
  ],
  "CollectChestTiles": [
    {
      "Tile": {
        "X": 4,
        "Y": 3
      },
      "Name": "Output"
    },
    {
      "Tile": {
        "X": 5,
        "Y": 3
      },
      "Name": "Output"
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
  ]
}
```

**Note:** If `LoadChestTiles` and `CollectChestTiles` are on the same tile, `LoadChestTiles` will be registered first but only if the player is currently holding an item. Otherwise `CollectChestTiles will be registered.

### EventTiles
A list of tiles (which trigger upon walking on) that utilize the vanilla `Action` map tile properties and Solid Framework's [SpecialActions](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions).

Each tile under `EventTiles` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Tile` | `true` | The tile location, starting from the top-left of the building. | `0, 0`
`Action` | `false` | The vanilla map tile [Action](https://stardewvalleywiki.com/Modding:Maps#Tile_properties). | `N/A`
`SpecialAction` | `false` | See [SpecialActions](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions). | `N/A`

Example usage of `EventTiles`, utilizing the various vanilla `Action` tiles:
```jsonc
{
  "Name": "Warp Pad",
  "Description": "A warp pad.",

  "Size": {
    "X": 5,
    "Y": 4
  },
  "SortTileOffset": 3,
  "CollisionMap": "OXXXO\nXOOOX\nXOOOX\nXOXXX",
  "FadeWhenBehind": false,

  "EventTiles": [
    {
      "Tile": {
        "X": 1,
        "Y": 1
      },
      "Action": "Dialogue Hello there, @"
    },
    {
      "Tile": {
        "X": 2,
        "Y": 2
      },
      "Action": "MagicWarp Farmhouse 2 2"
    },
    {
      "Tile": {
        "X": 3,
        "Y": 1
      },
      "Action": "Warp 2 2 Farmhouse"
    },
    {
      "Tile": {
        "X": 1,
        "Y": 2
      },
      "Action": "Dialogue [LocalizedText Strings\\StringsFromCSFiles:ShopMenu.cs.11488] This is raw text"
    }
  ]
}
```

Example usage of `EventTiles`, utilizing a `SpecialAction`:
```jsonc
{
  "Name": "Odd Tree",
  "Description": "...",
  "DrawShadow": false,

  "Size": {
    "X": 7,
    "Y": 3
  },
  "CollisionMap": "OOOOOOO\nOOXXXOO\nOOXXXOO",
  "EventTiles": [
    {
      "SpecialAction": {
        "OpenShop": {
          "Name": "Dwarf",
          "Type": "Vanilla"
        }
      },
      "Tile": {
        "X": 3,
        "Y": 3
      }
    }
  ]
}
```

Example usage of `DefaultSpecialEventAction`, utilizing a `SpecialAction`:
```jsonc
{
  "Name": "Warp Pad",
  "Description": "....",

  "Size": {
    "X": 5,
    "Y": 4
  },
  "DefaultSpecialEventAction": {
    "Warp": {
      "Map": "Mountain",
      "DestinationTile": {
        "X": 99,
        "Y": 27
      }
    }
  }
}
```

### IndoorItemMoves 
When this building is built as upgrade, interior items will be moved according to the given values.

Each item under `EventTiles` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Source` | `true` | The tile position on which any item will be moved, starting from the top-left of the building. | `0, 0`
`Destination` | `true` | The tile position to which to move the item, starting from the top-left of the building. | `0, 0`
`Size` | `false` | The tile size of the area to move, specified as a model with X and Y fields. | `1, 1`

Example usage of `IndoorItemMoves`:
```jsonc
{
  "Name": "Expanded Barn",
  "Description": "...",

  "Size": {
    "X": 7,
    "Y": 7
  },

  "IndoorMap": "Barn3",
  "IndoorMapType": "StardewValley.AnimalHouse",
  "HumanDoor": {
    "X": 1,
    "Y": 7
  },

  "IndoorItemMoves": [
    {
      "Source": {
        "X": 2,
        "Y": 3
      },
      "Destination": {
        "X": 14,
        "Y": 8
      },
      "Size": {
        "X": 1,
        "Y": 1
      }
    },
    {
      "Source": {
        "X": 1,
        "Y": 3
      },
      "Destination": {
        "X": 14,
        "Y": 7
      },
      "Size": {
        "X": 1,
        "Y": 2
      }
    }
  ]
}
```

### IndoorItems
A list of items to place (in the building's interior) when construction or upgrading. The `ItemID` can be given as an integer (it will be treated as object) or a [valid qualified item](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_items).

Each item under `IndoorItems` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`ItemID` | `true` | An [object id](https://stardewcommunitywiki.com/Modding:Object_data) or [qualified item id](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_items). | `N/A`
`Tile` | `true` | The tile position to which to move the item, starting from the top-left of the building. | `0, 0`
`Indestructible` | `false` | If true, prevents the player from destroying, picking up or moving the item. Only applicable to BigCraftables. | `false`

**Note:** The currently supported qualified item types are: (O) Objects, (BC) BigCraftables and (F) Furniture.


Example usage of `IndoorItems`:
```jsonc
{
  "Name": "Expanded Barn",
  "Description": "...",

  "Size": {
    "X": 7,
    "Y": 7
  },

  "IndoorMap": "Barn3",
  "IndoorMapType": "StardewValley.AnimalHouse",
  "HumanDoor": {
    "X": 1,
    "Y": 7
  },

  "IndoorItems": [
    {
      "ItemID": "(BC)99",
      "Tile": {
        "X": 3,
        "Y": 3
      },
      "Indestructible": true
    },
    {
      "ItemID": "(BC)101",
      "Tile": {
        "X": 2,
        "Y": 3
      },
      "Indestructible": false
    }
  ]
}
```


### IndoorMap
The name of the map to load, without any file extension. This can be the name of a vanilla map (such as "Barn3"), a map loaded via Content Patcher or maps loaded via the `Interiors` folder from Solid Foundation packs.

Example of using a vanilla map:
```jsonc
{
  "Name": "Expanded Barn",
  "Description": "...",

  "Size": {
    "X": 7,
    "Y": 7
  },

  "IndoorMap": "Barn3",
  "IndoorMapType": "StardewValley.AnimalHouse",
  "HumanDoor": {
    "X": 1,
    "Y": 7
  }
}
```

Example of using a map loaded via the `Interiors` folder:
```jsonc
{
  "Name": "Striped Tent",
  "Description": "A striped tent. Can be used to store things.",
  "DrawShadow": false,

  "Size": {
    "X": 6,
    "Y": 3
  },
  "CollisionMap": "XXXXXX\nXXOOXX\nXXOOXX",

  "IndoorMap": "StripedTent",
  "TunnelDoors": [
    {
      "X": 2,
      "Y": 2
    },
    {
      "X": 3,
      "Y": 2
    }
  ]
}
```

### IndoorMapType
The full name of the C# location class which will manage the building's interior location. The default value is "StardewValley.GameLocation".

An incomplete list of `StardewValley` location classes are as follows:
* StardewValley.AnimalHouse
* StardewValley.Locations.Cabin
* StardewValley.Locations.Cellar
* StardewValley.Locations.DecoratableLocation
* StardewValley.Locations.FarmCave
* StardewValley.Locations.FarmHouse
* StardewValley.Shed
* StardewValley.SlimeHutch


Example usage:
```jsonc
{
  "Name": "Expanded Barn",
  "Description": "...",

  "Size": {
    "X": 7,
    "Y": 7
  },

  "IndoorMap": "Barn3",
  "IndoorMapType": "StardewValley.AnimalHouse",
  "HumanDoor": {
    "X": 1,
    "Y": 7
  }
}
```

#### Custom Map Classes
You can utilize custom map classes by specifying the full class name. For example, a custom class (that inherits from GameLocation) with the name of `TestMapLocation` and a namespace of `ExampleMod.Locations` would look like so:
```jsonc
{
  "Name": "Test Building",
  "Description": "...",

  "Size": {
    "X": 3,
    "Y": 3
  },

  "IndoorMap": "test_map_file_name",
  "IndoorMapType": "ExampleMod.Locations.TestMapLocation",
  "IndoorMapTypeAssembly": "ExampleModAssemblyName"
}
```

**Note:** If using a custom map class, you must also populate `IndoorMapTypeAssembly` with the assembly name from which the class comes from.


### IndoorMapTypeAssembly
The assembly name, which is used in conjunction with the `IndoorMapType` property.

By default, `IndoorMapTypeAssembly` is set to "Stardew Valley".


Example usage:
```jsonc
{
  "Name": "Test Building",
  "Description": "...",

  "Size": {
    "X": 3,
    "Y": 3
  },

  "IndoorMap": "test_map_file_name",
  "IndoorMapType": "ExampleMod.Locations.TestMapLocation",
  "IndoorMapTypeAssembly": "ExampleModAssemblyName"
}
```

**Note:** If using a custom map class for `IndoorMapType`, you must also populate `IndoorMapTypeAssembly` with the assembly name from which the class comes from.


### InputFilters
A list of filters that can restrict the items which be inputted into the building.

Each item under `InputFilters` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`RestrictedItems` | `true` | A list of `RestrictedItem` which define the [context tags](https://stardewvalleywiki.com/Modding:Items#Context_tags) and other filter properties. | `N/A`
`FilteredItemMessage` | `false` | The message to display when the inputted item is rejected due to the filter. | `N/A`
`InputChest` | `true` | The name of the chest to check against the filter rules against. | `N/A`

Each item under `RestrictedItem` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`RequiredTags` | `true` | A list of [context tags](https://stardewvalleywiki.com/Modding:Items#Context_tags) that the input item must have to be filtered. | `N/A`
`MaxAllowed` | `false` | The maximum quantity of the item to be allowed for storage in the `Load` chest.<br/>Use a value greater or equal to 0 to enable this check. | `-1`
`RejectWhileProcessing` | `false` | If this is `true`, then the input will be rejected while the building is processing items. | `false`
`Condition` | `false` | A [game state query](https://github.com/Floogen/SolidFoundations/wiki/Game-State-Queries) which determines if the input should be rejected. | `N/A`
`ModDataFlags` | `false` | A list of arbitrary building flags to check for. If any match, the input will be rejected.<br/>[See this section for details](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property#ModDataFlags). | `N/A`

Example usage:
```jsonc
{
  "Name": "Wine Maker",
  "Description": "...",

  "Chests": [
    {
      "Name": "Input",
      "Type": "Load",
      "Sound": "Ship",
      "InvalidItemMessage": "The wine maker can't process this.",
      "InvalidCountMessage": "You don't have the minimum required amount for this to be processed.",
      "ChestFullMessage": "The wine maker is full.",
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
      "DisplayTile": "2.9, 2",
      "DisplayHeight": 1.5
    }
  ],
  "InputFilters": [
    {
      "InputChest": "Input",
      "RestrictedItems": [
        {
          "RequiredTags": [
            "category_fruits"
          ],
          "MaxAllowed": 40
        }
      ],
      "FilteredItemMessage": "The wine maker can't process anymore items."
    }
  ],
  "ItemConversions": [
    {
      "RequiredTags": [
        "category_fruits"
      ],
      "RequiredCount": 10,
      "MaxDailyConversions": 40,
      "MinutesPerConversion": 10,
      "RefreshMaxDailyConversions": true,
      "SourceChest": "Input",
      "DestinationChest": "Output",
      "ProducedItems": [
        {
          "ItemID": "348",
          "MinCount": 1,
          "MaxCount": 5,
          "Chance": 1.0,
          "PreserveType": "Wine",
          "PreserveID": "DROP_IN",
          "Condition": null
        }
      ]
    }
  ]
}
```

### NonInstancedIndoorLocation
The name to give the building's interior to be used as a non-instance, like `FarmHouse` and `Greenhouse` for their buildings.

Each `NonInstancedIndoorLocation` can only be used by one building. If the location is already in use (e.g. because the player has two of this building), each subsequent building will use the `IndoorMap` and `IndoorMapType` instead.

For example, the first greenhouse building will use the global `Greenhouse` location, and any subsequent greenhouse buildings will use a separate instanced location. 

Example usage:
```jsonc
{
  "Name": "Witch Hut",
  "Description": "...",
  "DrawShadow": true,

  "Size": {
    "X": 7,
    "Y": 3
  },

  "IndoorMap": "IslandWitchHouse",
  "NonInstancedIndoorLocation": "IslandWitchHouse",
  "HumanDoor": {
    "X": 3,
    "Y": 3
  }
}
```

**Note** If using this property, you must also define the `IndoorMap` and `IndoorMapType` properties.


## PaintMasks
A list of paint masks to use for color overlays, via the painting menu and according to the user's preference.

For the buildings themselves, a `paint_mask.png` must exist under the building's folder.

For building skins, you can optionally specify individual paint masks via the `PaintMaskTexture` property. These individual paint masks must exist within the `Skins` subfolder.

If not using individual paint masks for building skins, they will instead use the building's default paint mask (if given).

### Mask Color Codes
Paint masks consist of three different colors, which the game will use to overlay user choosen colors.

These paint masks use specific colors and are used in the following order:
Color Name | RGB
------------ | -------------
`Red` | `255, 0, 0`
`Green` | `0, 255, 0`
`Blue` | `0, 0, 255`

These colors must be used as they are defined, otherwise the game won't detect them while applying the overlays.

See the paint mask from the [Expanded Barn](https://github.com/Floogen/SolidFoundations/tree/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings/Expanded%20Barn), in the example pack.

![](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings/Expanded%20Barn/paint_mask.png)

You aren't required to use all the colors. If your `PaintMasks` only defines two layers, you only need to use `Red` and `Green` as your overlay.

See the paint mask from the [Camping Tent](https://github.com/Floogen/SolidFoundations/tree/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings/Camping%20Tent), in the example pack.

![](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings/Camping%20Tent/paint_mask.png)

Example usage:
```jsonc
{
  "Name": "Camping Tent",
  "Description": "A camping tent.",
  "DrawShadow": false,

  "Size": {
    "X": 3,
    "Y": 4
  },
  "CollisionMap": "XXX\nXXX\nXXX\nXOX",

  "PaintMasks": [
    {
      "Name": "Flare"
    },
    {
      "Name": "Stakes",
      "MinBrightness": -10,
      "MaxBrightness": 5
    }
  ],
  "Skins": [
    {
      "ID": "Stardrop",
      "Name": "Stardrop Camping Tent",
      "Description": "First skin.",
      "Texture": "skin_1",
      "PaintMaskTexture": "special_mask",
      "PaintMasks": [
        {
          "Name": "Flare"
        },
        {
          "Name": "Stakes",
          "MinBrightness": -10,
          "MaxBrightness": 5
        }
      ]
    },
    {
      "ID": "Leather",
      "Name": "Leather Camping Tent",
      "Description": "...",
      "Texture": "skin_2",
      "PaintMasks": [
        {
          "Name": "Flare"
        },
        {
          "Name": "Stakes",
          "MinBrightness": -10,
          "MaxBrightness": 5
        }
      ]
    },
    {
      "ID": "Monster",
      "Name": "Monster Leather Camping Tent",
      "Description": "...",
      "Texture": "skin_3",
      "PaintMasks": [
        {
          "Name": "Flare"
        },
        {
          "Name": "Stakes",
          "MinBrightness": -10,
          "MaxBrightness": 5
        }
      ]
    }
  ]
}
```


### TileProperties   
The [map tile properties](https://stardewvalleywiki.com/Modding:Maps#Known_tile_properties) to be set.

Each property under `TileProperties` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`LayerName` | `true` | The name of the map layer whose tiles to change. | `N/A`
`Tiles` | `true` | A list of tiles. | `N/A`


Each tile under `Tiles` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Tile` | `true` | The tile position, starting from the top-left of the building | `0, 0`
`Key` | `true` | The tile property name. | `N/A`
`Value` | `false` | The optional tile value to set (omitting will result it in being null). | `N/A`


Example usage:
```jsonc
{
  "Name": "Camping Tent",
  "Description": "A camping tent.",

  "Size": {
    "X": 3,
    "Y": 4
  },
  "CollisionMap": "XXX\nXXX\nXXX\nXOX",
  "TileProperties": [
    {
      "LayerName": "Back",
      "Tiles": [
        {
          "Tile": {
            "X": 0,
            "Y": 3
          },
          "Key": "WaterSource",
          "Value": "T"
        }
      ]
    }
  ],

  "IndoorMap": "CustomTent",
  "TunnelDoors": [
    {
      "X": 1,
      "Y": 3
    }
  ]
}
```
A content pack for **Solid Foundations** (SF) allows mod authors to create custom buildings with the following benefits:
* Dynamic, animation-supported texture overlays, with optional conditions
* Custom interiors
* Item production via user-defined rules
* Building skin variation
* Custom material cost and build rules
* Custom exterior collision
* Dynamic "touch" and "walk" player actions (such as warping when player walks on a tile)
* ...and much more!

Solid Foundations content packs are compatible with other SF packs, meaning you can have as many custom buildings as you would like!

### TL;DR Edition
1. Create a parent folder with the content pack's name.

    a. Optionally create a `i18n` folder under the content pack folder to host the mod's [translation files](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Translation).
2. Create and fill in `manifest.json` as a [content pack](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest).
3. Create a `Buildings` folder, add it under the content pack's main folder.

    a. Optionally create an `Interiors` folder besides the `Buildings` folder, to store any maps (TMX) files.
4. Create a sub-folder under `Buildings` with the name of the building.

    a. The name of the folder(s) under `Buildings` do not matter.
5. Create a `building.json` under the created sub-folder, using the required fields [found here](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties).
6. Create a `building.png` under the same sub-folder.
7. Optionally create a `Skins` folder under the created sub-folder. See the [building skins](https://github.com/Floogen/SolidFoundations/wiki/Creating-a-Content-Pack#skins-json-example) section for more details.
8. Optionally create a `Sprites` folder under the created sub-folder. See the [draw layers](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property) page for more details.

### Tip: Reloading SF Packs
It is highly recommended to utilize the [SMAPI command](https://github.com/Floogen/SolidFoundations/wiki/SMAPI-Commands#reloading) `sf_reload` while building your Solid Foundations content pack. This allows for reloading your content pack while playing Stardew Valley, skipping the need to restart the game for every change you make.

***
# Structure
A **Solid Foundations** content pack consists of the following structure:
```
[SF] Example Pack
├── manifest.json
│
├── i18n
│   └── default.json
│
├── Buildings
│   ├── Camping Tent
│   │   ├── building.json
│   │   ├── building.png
│   │   ├── paint_mask.png
│   │   └── Skins
│   │       ├── custom_paint_mask.png
│   │       ├── example_skin_1.png
│   │       ├── SkinNamesCanBeAnything.png
│   │       └── other_skin_example.png
│   │
│   ├── Forge
│   │   ├── building.json
│   │   ├── building.png
│   │   └── Sprites
│   │       └── lava_animations.png
│   │
│   └── Warp Pad
│       ├── building.json
│       └── building.png
└── Interiors
    ├── CustomTent.tmx
    └── StripedTent.tmx
```

If this is your first time creating a content pack, it may be useful to read the [Stardew Valley Wiki for creating a content pack](https://stardewvalleywiki.com/Modding:Content_packs).

&nbsp;
# First Steps
The first step to making your content pack is to create a top level folder with the name of your content pack. For example: `[SF] Example Pack`.

After that, you'll want to create the `manifest.json` file under that folder. Detailed instructions can be found on the [Stardew Valley Wiki](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest). Additionally, you can check out the [example manifest.json](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/manifest.json) as a reference.

For example:
```
[SF] Example Pack
└──  manifest.json
```
<br/><br/>
It is important to note that the `manifest.json` file must contain the following for it to be a content pack by Solid Foundations:
```json
"ContentPackFor": {
    "UniqueID": "PeacefulEnd.SolidFoundations",
    "MinimumVersion": "USE.LATEST.VERSION"
}
```

**Note:** Replace `"MinimumVersion": "USE.LATEST.VERSION"` with the latest version number of Solid Foundations [found here](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/SolidFoundations.csproj#L3).

&nbsp;
# Creating Buildings

### The folder structure
You will first need to create a `Buildings` folder underneath your main content pack folder.

After creating the `Buildings` folder you'll want to create a sub-folder **for every building** you want to add, like so:
```
.
└── Buildings
    ├── Camping Tent
    │
    ├── Forge
    │
    └── Warp Pad
```

You can also have sub-folders under the `Buildings` folder for organizing, like so:
```
.
└── Buildings
    ├── Standard Buildings
    │   ├── Camping Tent
    │   └── Warp Pad
    │
    └── Buildings That Make Stuff
        └── Forge
```

&nbsp;
## Adding the building
To add a building to your content pack, the framework requires a `building.json` under each sub-folder of `Buildings`.

For example: 
```
.
└── Buildings
    ├── Camping Tent
    │   ├── building.json
    │   └── building.png
    │
    ├── Forge
    │   ├── building.json
    │   └── building.png
    │   └── Sprites
    │       └── lava_animations.png
    │
    └── Warp Pad
        ├── building.json
        └── building.png
```

The file `building.json` determines the appearance and behavior for the building.

An overview of the required properties for `building.json`:

Property |  | Description | Default
------------ | ------------- | ------------- | -------------
`Id` | **Optional**<sup>[1](#idOptional)</sup>  | The ID of the building, which **must not** contain spaces and **must be unique** across all SF packs.<br/>**Required** if using translations.<br/><br/>If not given, the framework will automatically set it like so:<br/> `PACK.UNIQUE.ID_BuildingNameNoSpaces`. | `N/A`
`Name` | **Required** | Name of the building, which **can** contain spaces. | `N/A`
`Description` | **Required** | The description of the building. | `N/A`
`Size` | **Required** | The "physical" dimensions of the building, measured in tiles. | `N/A`
`SourceRect` | **Optional**<sup>[2](#optionallyRequired)</sup> | The building's base texture in pixels, given in the form "x y width height" (e.g. "0 0 112 128"). | The size of `building.png`

1. <a name="idOptional"> The `Id` is optional, but only if not using translations. If using translations, you will need to explicitly set the `Id`.
2. <a name="optionallyRequired"> Only required if the `building.png` contains more sprites than the building's base sprite (i.e. it contains any animations or overlays). Otherwise `SourceRect` will default to the total size of `building.png`.

With just the above properties (and the required `building.png`), your static and cost free building will be added to Robin's shop.

[See the Building Properties page](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties) for details on all the available properties.


### Basic JSON example
This is a simple `building.json`, which adds a static (non-animated) building that requires 50 wood, 25 hardwood and 2000 gold.

```jsonc
{
  "Name": "Worn Down Building",
  "Description": "...",
  "DrawShadow": false,

  "Size": {
    "X": 7,
    "Y": 3
  },
  "CollisionMap": "XOXXXXX\nXOXXXXX\nXOXXXXX"

  "BuildCost": 2000,
  "BuildMaterials": [
    {
      "ItemID": 709,
      "Amount": 25
    },
    {
      "ItemID": 388,
      "Amount": 50
    }
  ]
}
```

The `Size` property determines the "physical" size of the building for collision and placement. This size can be smaller or larger (in tiles) than the actual `building.png`, which can be seen in the above example with the `Size.Y` value being shorter (by 4 tiles) to allow characters to move behind the building.

The optional `CollisionMap` property is used to determine which tiles within the building that the farmer can walk through. `X` values prevent movement, while `O` values allow for movement. See the [CollisionMap Property](https://github.com/Floogen/SolidFoundations/wiki/CollisionMap-Property) page for more details.

### Basic building example
The corresponding `building.png`

![](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings/Worn%20Down%20Building/building.png)

See the [example pack](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings) for references on how to create your buildings.


***

### Interior JSON example
This is a simple `building.json`, which utilizes the `IndoorMap` property to warp the player into the "StripedTent" map.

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
  ],

  "BuildCost": 2000,
  "BuildMaterials": [
    {
      "ItemID": 428,
      "Amount": 25
    },
    {
      "ItemID": 388,
      "Amount": 25
    }
  ]
}
```

The `IndoorMap` property can accept vanilla maps (such as "Barn3"), maps loaded via Content Patcher or maps listed under the `Interiors` folder.


Example folder structure utilizing the `Interiors` folder:
```
[SF] Example Pack
├── manifest.json
│
├── Buildings
│   └── Striped Tent
│       ├── building.json
│       └── building.png
└── Interiors
    └── StripedTent.tmx
```

***


### Animated JSON example
This is an animated `building.json`, which only plays when the current location has sunny weather.

```jsonc
{
  "Name": "Balloon",
  "Description": "...",
  "DrawShadow": false,

  "SourceRect": "0 0 96 176",
  "Size": {
    "X": 6,
    "Y": 2
  },
  "CollisionMap": "OOXXOO\nOXXXXO",
  "DrawLayers": [
    {
      "SourceRect": "0 0 96 176",
      "DrawPosition": {
        "X": 0,
        "Y": 0
      },
      "HideBaseTexture": true,
      "Sequences": [
        {
          "Frame": 0,
          "Duration": 250
        },
        {
          "Frame": 2,
          "Duration": 500
        },
        {
          "Frame": 1,
          "Duration": 500
        },
        {
          "Frame": 2,
          "Duration": 250
        }
      ],
      "Condition": "WEATHER Here sunny"
    }
  ]
}
```

You can see `DrawLayers` was given, which handles the overlays (animated or static) for the building.

For more details on overlaying static or animated layers, see the [DrawLayers Property](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property) page.

The example is using the `Condition` property under `DrawLayers`, with the value of `"WEATHER Here sunny"`. This forces the animation to only play when the current location's weather is sunny.

For more details on conditions, see the [Condition Property](https://github.com/Floogen/SolidFoundations/wiki/Condition-Property) page.

### Animated building example
The corresponding `building.png`

![](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings/Balloon/building.png)

***

### Skins JSON example
This is an example `building.json`, which utilizes the `Skins` property to allow for different appearance options when purchasing your building via Robin.

```jsonc
{
  "Name": "Camping Tent",
  "Description": "A camping tent.",
  "DrawShadow": false,
  "UpgradeSignTile": "1, 3",
  "UpgradeSignHeight": 24.0,

  "Skins": [
    {
      "ID": "Stardrop",
      "Name": "Stardrop Camping Tent",
      "Description": "First skin.",
      "Texture": "skin_1"
    },
    {
      "ID": "Leather",
      "Name": "Leather Camping Tent",
      "Description": "...",
      "Texture": "skin_2"
    },
    {
      "ID": "Monster",
      "Name": "Monster Leather Camping Tent",
      "Description": "...",
      "Texture": "skin_3"
    }
  ],

  "Size": {
    "X": 3,
    "Y": 4
  },
  "CollisionMap": "XXX\nXXX\nXXX\nXOX",

  "IndoorMap": "CustomTent",
  "TunnelDoors": [
    {
      "X": 1,
      "Y": 3
    }
  ],

  "BuildCost": 1000,
  "BuildMaterials": [
    {
      "ItemID": 428,
      "Amount": 25
    },
    {
      "ItemID": 388,
      "Amount": 25
    }
  ]
}
```

The `Skins` property accepts a list of skins with unique `ID` values. Each `Texture` value should match a file name (without extension) of the images underneath the `Skins` folder.

The building's folder structure: 
```
.
└── Buildings
    └── Camping Tent
        ├── building.json
        ├── building.png
        ├── paint_mask.png
        └── Skins
            ├── skin_1.png
            ├── skin_2.png
            ├── skin_3.png
            └── custom_paint_mask.png
```

**Note:** The file name of the skin doesn't matter, so long as it matches to the given `Skins.Texture` value (excluding file extensions).

[See the Skins Properties page](https://github.com/Floogen/SolidFoundations/wiki/Skins-Properties) for more details.

### Building skins example
The corresponding sprites for the given skins.

![](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings/Camping%20Tent/Skins/skin_1.png)

![](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings/Camping%20Tent/Skins/skin_2.png)

![](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings/Camping%20Tent/Skins/skin_3.png)


***


### Factory JSON example
This `building.json` is a "factory" (i.e. a building that produces items via the `ItemConversions` property, like the [Mill](https://stardewvalleywiki.com/Mill)), which produces 1 to 5 [Iron Bars](https://stardewvalleywiki.com/Iron_Bar) for every piece of [Iron Ore](https://stardewvalleywiki.com/Iron_Ore) inputted.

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
  "CollisionMap": "XXXXXXXXXX\nXXXXXXXXXX\nXXXXXXXXXX\nXXXXXXXXXX\nXXXXOOXXXX\nXXOOOOOOXX\nXXXOOOOXXX\nXXXXOOXXXX\nXXXXOOXXXX\nXXXXOOXXXX",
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

The `ItemConversions` in this instance converts up to 10 pieces of Iron Ore every 20 in-game minutes (e.g. from 6:00 AM to 6:20 AM it will process a max of 10 Iron Ores). Since it also utilizes the `RefreshMaxDailyConversions` property, this "factory" will continue to process Iron Ores every 20 in-game minutes, so long as it has the ore within its `SourceChest`.

See the [ItemConversions Property](https://github.com/Floogen/SolidFoundations/wiki/ItemConversions-Property) page for more details.

***

# Next Step
If you're looking for examples, see the [example pack](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings).

See this page for a [full list of building properties](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties).
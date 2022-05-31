A content pack for **Solid Foundations** (SF) allows mod authors to create custom buildings with the following benefits:
* ...

Solid Foundations content packs are compatible with other SF packs, meaning you can have as many custom buildings as you would like!

### TL;DR Edition
1. Create a parent folder with the content pack's name.
2. Create and fill in `manifest.json` as a [content pack](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest).
3. Create a `Buildings` folder, add it under the content pack's main folder.
4. Create a sub-folder under `Buildings` with the name of the building.

    a. The name of the folder(s) under `Accessories` do not matter.
5. Create a `building.json` under the created sub-folder, using the required fields [found here](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties).
6. Create a `building.png` under the same sub-folder.
7. Optionally create a `Skins` folder under the created sub-folder. See the [building skins]() section for more details.

### Tip: Reloading SF Packs
It is highly recommended to utilize the [SMAPI command](https://github.com/Floogen/SolidFoundations/wiki/SMAPI-Commands#reloading) `sf_reload` while building your Solid Foundations content pack. This allows for reloading your content pack while you're playing Stardew Valley, skipping the need to restart the game for every change you make.

***
# Structure
A **Solid Foundations** content pack consists of the following structure:
```
[SF] Example Pack
├── manifest.json
│
└── Buildings
    ├── Camping Tent
    │   ├── building.json
    │   ├── building.png
    │   └── Skins
    │       ├── example_skin_1.png
    │       ├── SkinNamesCanBeAnything.png
    │       └── other_skin_example.png
    │
    ├── Forge
    │   ├── building.json
    │   └── building.png
    │
    └── Warp Pad
        ├── building.json
        └── building.png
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

**Note:** Replace `"MinimumVersion": "USE.LATEST.VERSION"` with the latest version number of Fashion Sense [found here](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/SolidFoundations.csproj#L3).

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
    │
    └── Warp Pad
        ├── building.json
        └── building.png
```

The file `building.json` determines the appearance and behavior for the building.

An overview of the required properties for `building.json`:

Property |  | Description | Default
------------ | ------------- | ------------- | -------------
`Name` | **Required** | Name of the building, which **can** contain spaces. | `N/A`
`Description` | **Required** | The description of the building. | `N/A`
`Size` | **Required** | The "physical" dimensions of the building, measured in tiles. | `N/A`

With just the above properties (and the required `building.png`), your static (and cost free) building will be added to Robin's shop.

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

The optional `CollisionMap` property is used to determine which tiles within the building that the farmer can walk through. `X` values prevent movement, while `O` values allow for movement. See the [CollisionMap Property]() page for more details.

### Basic building example
The corresponding `building.png`

![](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings/Worn%20Down%20Building/building.png)

See the [example pack](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings) for references on how to create your buildings.


***

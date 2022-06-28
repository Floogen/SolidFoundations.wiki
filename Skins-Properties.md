This property contains a list of alternative appearances for the building, which can be selected via Robin's construction menu.

`Skins` have the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`ID` | `true` | A string that defines this appearance.<br/>Must be unique against for this building. | `N/A`
`Name` | `true` | The name to be displayed in the construction menu. | `N/A`
`Description` | `true` | The description to be displayed in the construction menu. | `N/A`
`Texture` | `true` | The name of the texture to use, located under the `Skins` folder.<br/>The name must omit any file extensions. | `N/A`
`Metadata` | `true` | A list of custom properties applied to the building on construction. | `N/A`
`PaintMasks` | `false` | Accepts a list of paint mask data, to allow for custom painting of the building by the user.<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#paintmasks) | `N/A`
`PaintMaskTexture` | `false` | The name of the paint mask texture to optionally use, located under the `Skins` folder.<br/>The name must omit any file extensions.<br/><br/>If not given, the skin will use the building's `paint_mask.png` (if it exists). | `N/A`

Example usage:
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
  ],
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
[Content Patcher](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide.md#what-is-content-patcher) is a powerful tool which allows you to edit game / custom assets based on [various conditions](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-tokens-guide.md#conditions).

Solid Foundations integrates with Content Patcher by detecting any patches made against `Data/BuildingsData` and allows for further functionality via tokens.

**Note:** Using Content Patcher along with Solid Foundations requires a fair bit of understanding of both mods and this part of the Wiki assumes you are familiar with them. If you are not, please read over the [Creating a Content Pack](https://github.com/Floogen/SolidFoundations/wiki/Creating-a-Content-Pack) and Content Patcher's [Author Guide](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide.md) before proceeding.

## Using Content Patcher
To utilize Content Patcher, you'll need to first make a content pack for Content Patcher with a required dependency on Solid Foundations.

An example `manifest.json` for a Content Patcher content pack:
```jsonc
{
  "Name": "Content Patcher Examples For Solid Foundations",
  "Author": "ExampleAuthor",
  "Version": "1.0.0",
  "Description": "Tests for using Content Patcher to modify Solid Foundations packs.",
  "UniqueID": "ExampleAuthor.ContentPatcherForSolidFoundations",
  "UpdateKeys": [ "Nexus:???" ],
  "ContentPackFor": {
    "UniqueID": "Pathoschild.ContentPatcher"
  },
  "Dependencies": [
    {
      "UniqueID": "PeacefulEnd.SolidFoundations",
      "IsRequired": true
    }
  ]
}
```

### Making Property Changes
To start making changes to the building's properties, you'll need to create a `content.json` file. This file is utilized by Content Patcher to detect which changes the content pack wants to make.

Example of a `content.json` targeting the [Balloon](https://github.com/Floogen/SolidFoundations/tree/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings/Balloon) building in the example pack to modify its `DefaultAction`:
```jsonc
{
  "Format": "1.26.0",
  "Changes": [
        {
      "Action": "EditData",
      "Target": "Data/BuildingsData",
      "Fields": {
        "PeacefulEnd.SolidFoundations.ExamplePack_Balloon": {
          "DefaultAction": "Dialogue This has been edited by Content Patcher. Neat!"
        }
      }
    }
  ]
}
```

More examples can be found in the [Content Patcher portion of the example pack](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BCP%5D%20Example%20Pack/content.json).

### About `Data/BuildingsData`
You'll note in the above example that the Content Patcher `content.json` is targeting `Data/BuildingsData`. This path contains the list of all custom buildings added by Solid Foundations.

**Note:** Targeting `Data/BuildingsData` is [forwards compatible](https://github.com/Floogen/SolidFoundations/wiki/Forward-Compatibility), as it is the game file that will contain the vanilla and custom buildings added via the custom building support coming with [Stardew Valley's v1.6 update](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_buildings).

### Targeting a Building
To target a building's `building.json` for modification, you will need the building's `ID`.

Solid Foundations, unless the `building.json` specifies the property manually, populates the `ID` field in the following format:
`UniqueID_BuildingName`

The `UniqueId` is extracted from your SF pack's `manifest.json`, which can be seen in the [example pack here](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/manifest.json#L6).

The `BuildingName` is the `Name` property found in your `building.json`, which from the above example is "Balloon".

### Editing the Building's Sprite
The building's base sprite `building.png` can be targeted by Content Patcher via the following token:
`{{PeacefulEnd.SolidFoundations/BuildingTexture:UniqueID_BuildingName}}`

Example usage (changes the example Balloon building's sprite):
```jsonc
...
{
  "Action": "EditImage",
  "Target": "{{PeacefulEnd.SolidFoundations/BuildingTexture:PeacefulEnd.SolidFoundations.ExamplePack_Balloon}}",
  "FromFile": "assets/balloon_override.png",
  "PatchMode": "Replace",
  "ToArea": {
    "X": 0,
    "Y": 0,
    "Width": 288,
    "Height": 176
  }
}
```

### Checking if a Building Exists
You can check if a building (custom or otherwise) exists via Content Patcher by using the following token:
`{{PeacefulEnd.SolidFoundations/IsBuildingHere:UniqueID_BuildingName@LocationName}}`

This will return "True" or "False", depending if Solid Foundations can find a match to the building's name within the given location.

Example usage (Changes the dialogue for the example Worn Down Building to state if any Balloon buildings exist):
```jsonc
...
{
  "Action": "EditData",
  "Target": "Data/BuildingsData",
  "Fields": {
    "PeacefulEnd.SolidFoundations.ExamplePack_WornDownBuilding": {
      "DefaultAction": "Dialogue Does Balloon building exist on the farm: {{PeacefulEnd.SolidFoundations/IsBuildingHere:PeacefulEnd.SolidFoundations.ExamplePack_Balloon@Farm}}"
    }
  }
}
```

For vanilla buildings, you can specify the name instead of the `UniqueID_BuildingName` convention like so:
`{{PeacefulEnd.SolidFoundations/IsBuildingHere:Mill@LocationName}}`

### Update Rates
You can use any of the update rates available to Content Patcher and Solid Foundations will detect them accordingly.
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Name` | `true` | Name of the building, which **can** contain spaces. | `N/A`
`Description` | `true` | The description of the building. | `N/A`
`Size` | `true` | The "physical" dimensions of the building, measured in tiles. | `N/A`
`SourceRect` | `true`<sup>[1](#optionallyRequired)</sup> | The building's base texture in pixels, given in the form "x y width height" (e.g. "0 0 112 128"). | The size of `building.png`
`Skins` | `false` | A list of alternative appearances for the building, which can be selected via Robin's construction menu.<br/>[See this page for more details.](https://github.com/Floogen/SolidFoundations/wiki/Skins-Properties) | `N/A`
`DrawShadow` | `false` | If true, the building will be drawn with the vanilla shadow according to its `Size.X` property. Otherwise if false, no shadow will be drawn. | `false`
`UpgradeSignTile` | `false` |  The tile position relative to the top-left corner of the building where the upgrade sign will be placed when Robin is building an upgrade, in the form "x, y". | `0, 0`
`UpgradeSignHeight` | `false` | The pixel height of the upgrade sign when Robin is building an upgrade. | `0`
`FadeWhenBehind` | `false` | If true, the building will fade partially when the player is behind it. | `true`
`SeasonOffset` | `false` |  A pixel offset to apply each season. This is applied to the SourceRect position by multiplying the offset by 0 (spring), 1 (summer), 2 (fall), or 3 (winter). Default 0, so all seasons use the same source rect.  | `0, 0`
`DrawOffset` | `false` | A pixel offset applied to the building sprite's placement in the world. | `0`
`SortTileOffset` | `false` |  The Y tile offset applied when figuring out render layering (e.g. a value of 2.5 will treat the building as if it was 2.5 tiles further up the screen for the purposes of layering). | `0`
`CollisionMap` | `false` |  An ASCII text block which indicates which of the building's tiles the players can walk onto, where each character can be `X` (blocked) or `O` (passable).<br/>[See this page for more details.](https://github.com/Floogen/SolidFoundations/wiki/CollisionMap-Property) | All tiles blocked


1. <a name="optionallyRequired"> Only required if the `building.png` contains more sprites than the building's base sprite (i.e. it contains any animations or overlays). Otherwise `SourceRect` will default to the total size of `building.png`.
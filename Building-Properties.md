Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Name` | `true` | Name of the building, which **can** contain spaces. | `N/A`
`Description` | `true` | The description of the building. | `N/A`
`Size` | `true` | The "physical" dimensions of the building, measured in tiles. | `N/A`
`SourceRect` | `true`<sup>[1](#optionallyRequired)</sup> | The building's base texture in pixels, given in the form "<x> <y> <width> <height>" (e.g. "0 0 112 128"). | `The size of building.png`


1. <a name="optionallyRequired"> Only required if the `building.png` contains more sprites than the building's base sprite (i.e. it contains any animations or overlays). Otherwise `SourceRect` will default to the total size of `building.png`.
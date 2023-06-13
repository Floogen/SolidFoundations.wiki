This property consists of a list of textures to draw over or under the base sprite of the building, which can include conditional animations.

`DrawLayers` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`SourceRect` <sup>[1](#backported)</sup> | `true` | The overlay texture in pixels, given in the form "x y width height".<br/>If FrameCount is greater than 1, this is the area of the first frame.  | `N/A`
`DrawPosition` <sup>[1](#backported)</sup> | `true` | The tile position at which to draw the layer's texture, relative to the building's top-left corner tile. | `0, 0`
`AnimalDoorOffset` <sup>[1](#backported)</sup> | `false` | A pixel offset applied to the draw layer when the animal door is open.<br/>While the door is opening, the percentage open is applied to the offset (e.g. 50% open = 50% offset). | `0, 0`
`Condition` <sup>[2](#extendedFeature)</sup> | `false` | A [game state query](https://github.com/Floogen/SolidFoundations/wiki/Game-State-Queries) which determines if the overlay will be played or skipped.  | `N/A`
`DrawBehindBase` <sup>[2](#extendedFeature)</sup> | `false` | If true, this layer will be drawn behind the base building sprite. | `false`
`DrawInBackground` <sup>[1](#backported)</sup> | `false` | If true, this layer will be drawn in the background (similar to flooring). | `false`
`FrameCount` <sup>[1](#backported)</sup> | `false` | If greater than 1, then the overlay will be animated automatically. | `1`
`FrameDuration` <sup>[1](#backported)</sup> | `false` | The duration that each frame will be played at in milliseconds. | `90`
`FramesPerRow` <sup>[1](#backported)</sup> | `false` | If greater than 1, determines how many "frames" to use per row (based on SourceRect).<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property#framesperrow-details) | `-1`
`HideBaseTexture` <sup>[2](#extendedFeature)</sup> | `false` | If true, the original building texture will be hidden. | `-1`
`ModDataFlags` <sup>[2](#extendedFeature)</sup> | `false` | A list of arbitrary flags to check for. If any fail to match, the overlay will be skipped<br/>[See this section for details](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property#ModDataFlags). | `N/A`
`OnlyDrawIfChestHasContents`<sup>[1](#backported)</sup> | `false` | Accepts a name of a chest within [Chests](https://github.com/Floogen/SolidFoundations/wiki/Chests-Property).<br/>If the given chest doesn't have items, then this layer will be skipped. | `N/A`
`Sequences` <sup>[2](#extendedFeature)</sup> | `false` | A list of [Sequences](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property#Sequences), which can be used for more control of the frames played (overrides `FrameCount`). | `[]`
`SkinFilter` <sup>[2](#extendedFeature)</sup> | `false` | A list of [Skin](https://github.com/Floogen/SolidFoundations/wiki/Skins-Properties) IDs which this layer will be active on.<br/>Use the value `Base_Texture` to include the base texture (no skin).<br/>Omit to have the layer used for all textures. | `[]`
`SortTileOffset` <sup>[1](#backported)</sup> | `false` | Applies a Y tile offset when rendering the layer (e.g. using a value of 1.1 will treat the layer as if it were 1.1 tiles up the screen). | `0`
`Texture` <sup>[1](#backported)</sup> | `false` | The optional name of the texture to use (without the file extension).<br/>If not given, it will utilize the building's `building.png` or skin texture (if used).<br/>[See this section for details.](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property#layer-texture) | `N/A`

1. <a name="backported"> This property is backported from Stardew Valley v1.6 and is [forward compatible](https://github.com/Floogen/SolidFoundations/wiki/Forward-Compatibility).

    a. Backported custom building features can be read about on the [official Stardew Valley wiki](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_buildings).
2. <a name="extendedFeature"> This backported property contains features that are extended by Solid Foundations.

&nbsp;
## Layer Texture
Each layer has its own `Texture` property that can be **optionally** specified.

If it is given, the framework checks the building's `Sprites` folder to find it match. If there are no matches, it will assume the texture is a vanilla texture (such as `LooseSprites/Cursors`) or a custom texture loaded via some external mod.

If it isn't given, the layer will use the building's `building.png` or [skin texture](https://github.com/Floogen/SolidFoundations/wiki/Skins-Properties) (if used).

**Note:** The texture's name should not contain the file's extension.

&nbsp;
## Sequences
This property allows users to better control how long individual frames are played and whether certain frames played at all (via `Condition` and `ModDataFlags`).

The `Sequence.Frame` property also allows for playing frames out of order, whereas `FrameCount` requires the frames to be played in sequence.

Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Frame` | `true` | The index of the frame (zero-indexed) to play.<br/>Can utilize `FramesPerRow` to which frames are played. | `N/A`
`Duration` | `true` | The duration that each frame will be played at in milliseconds.<br/>Supports the framework's [random function](https://github.com/Floogen/SolidFoundations/wiki/Random-Function). | `N/A`
`Condition` | `false` | A [game state query](https://github.com/Floogen/SolidFoundations/wiki/Game-State-Queries) which determines if the frame will be played or skipped. | `N/A`
`ModDataFlags` | `false` | A list of arbitrary building flags to check for. If any fail to match, the frame will be skipped<br/>[See this section for details](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property#ModDataFlags). | `N/A`
`ModifyFlags` | `false` | A [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#ModifyFlags) which allows for the manipulation of arbitrary flags associated to the building. | `N/A`
`PlaySound` | `false` | A [SpecialAction](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#PlaySound) which plays a given in-game sound, with optional pitch. | `N/A`

&nbsp;
## ModDataFlags
This property accepts a list of arbitary strings which are validated to see if the building has all the required flags. These flags can be added or removed via the `ModifyFlags` [SpecialActions](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions).

Flag checks can be inverted by prefixing `!` before the flag's name (i.e. "!Test" would check if the building **does not** have the "Test" flag).

Example usage:
```jsonc
{
  "Name": "Forgotten Shrine",
  "Description": "???",
  "DrawShadow": false,
  "FadeWhenBehind": false,

  "SourceRect": "0 0 48 48",
  "Size": {
    "X": 3,
    "Y": 2
  },
  "DrawLayers": [
    {
      "SourceRect": "48 32 16 16",
      "DrawPosition": {
        "X": 16,
        "Y": 28
      },
      "DrawInBackground": false,
      "SortTileOffset": 0,
      "Sequences": [
        {
          "Frame": 0,
          "Duration": 100
        },
        {
          "Frame": 1,
          "Duration": 100
        },
        {
          "Frame": 2,
          "Duration": 100
        },
        {
          "Frame": 3,
          "Duration": 100
        }
      ],
      "ModDataFlags": [
        "PassedTest"
      ]
    }
  ]
}
```

The above example only plays the `Sequence` if the building contains the "PassedTest" flag, which is set by a response within `DefaultSpecialAction`.

&nbsp;
## FramesPerRow Details
To give a visual aid for the `FramesPerRow` property, take the example of having a `FrameCount` of 4 and a `FramesPerRow` of 2:

```
┌───┬───┐
│ 1 │ 2 │
├───┼───┤
│ 3 │ 4 │
└───┴───┘
```


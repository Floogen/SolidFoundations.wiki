This property consists of a list of textures to draw over or under the base sprite of the building, which can include conditional animations.

`DrawLayers` has the following properties:
Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`SourceRect` | `true` | The overlay texture in pixels, given in the form "x y width height".<br/>If FrameCount is greater than 1, this is the area of the first frame.  | `N/A`
`DrawPosition` | `true` | The name to be displayed in the construction menu. | `N/A`
`Texture` | `false` | The name of the texture to use, located under the building's folder.<br/>The name must omit any file extensions. | `N/A`
`DrawInBackground` | `false` | If true, this layer will be drawn under the base sprite. | `false`
`SortTileOffset` | `false` | Applies a Y tile offset when rendering the layer (e.g. using a value of 1.1 will treat the layer as if it were 1.1 tiles up the screen). | `0`
`OnlyDrawIfChestHasContents` | `false` | Accepts a name of a chest within [Chests](https://github.com/Floogen/SolidFoundations/wiki/Chests-Property).<br/>If the given chest doesn't have items, then this layer will be skipped. | `N/A`
`FrameCount` | `false` | If greater than 1, then the overlay will be animated automatically. | `1`
`FramesPerRow` | `false` | If greater than 1, determines how many "frames" to use per row (based on SourceRect). | `-1`
`FrameDuration` | `false` | The duration that each frame will be played at in milliseconds. | `90`
`AnimalDoorOffset` | `false` | A pixel offset applied to the draw layer when the animal door is open.<br/>While the door is opening, the percentage open is applied to the offset (e.g. 50% open = 50% offset). | `0, 0`

### FramesPerRow Details
To give a visual aid for the `FramesPerRow` property, take the example of having a `FrameCount` of 4 and a `FramesPerRow` of 2:

```
┌───┬───┐
│ 1 │ 2 │
├───┼───┤
│ 3 │ 4 │
└───┴───┘
```


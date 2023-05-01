Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`TextureID` | `true` | Determines which texture the light will use.<br/>[See here for a list of light textures](https://github.com/Floogen/SolidFoundations/wiki/Light-Properties/#light-textures). | `4`
`Tile` | `true` | Where the light appears relative to the building. | `0, 0`
`TileOffsetInPixels` | `true` | Offsets the `Tile` value in pixels.<br/>For example, specifying `8, 4` would offset the light's position on `Tile` by 8 pixels to the right and 4 pixels down. | `0, 0`
`Color` | `false` | The RGBA color to use for the light. | `[ 255, 255, 255, 255 ]`
`Radius` | `true` | Determines how wide light will be.<br/>This can utilize the [random function](https://github.com/Floogen/SolidFoundations/wiki/Random-Function). | `0.0`
`UpdateIntervalMilliseconds` | `true` | Determines how frequently, in milliseconds, to recalculate the `Radius`. Only applicable if `Radius` is using a randomizer.<br/>This can utilize the [random function](https://github.com/Floogen/SolidFoundations/wiki/Random-Function). | `1000.0`

&nbsp;
## Light Textures
* 1: Lantern
* 2: Window
* 3: Not used by Stardew Valley, framework will use window texture (2)
* 4: Sconce
* 5: Cauldron
* 6: Indoor Window
* 7: Projector
* 8: Fish Tank

&nbsp;
## Example Building Using a Light
```json
{
  "Name": "Street Lamp",
  "Description": "...",
  "DrawShadow": false,

  "SourceRect": "0 0 16 64",
  "Size": {
    "X": 1,
    "Y": 1
  },

  "Lights": [
    {
      "TextureID": 4,
      "Tile": {
        "X": 0,
        "Y": -3
      },
      "TileOffsetInPixels": {
        "X": 14,
        "Y": 16
      },
      "Color": [ 255, 255, 255, 255 ],
      "Radius": {
        "RandomValue": {
          "Values": [ 1.5, 1.6, 1.4 ]
        }
      },
      "UpdateIntervalMilliseconds": {
        "RandomRange": {
          "Min": 800,
          "Max": 2000
        }
      }
    }
  ]
}
```
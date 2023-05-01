Random values can be generated or selected for certain properties.

### Supported Properties
* [DrawLayers.Sequence.Duration](https://github.com/Floogen/SolidFoundations/wiki/DrawLayers-Property#sequences)
* [Light.Radius](https://github.com/Floogen/SolidFoundations/wiki/Light-Property)
* [Light.UpdateIntervalMilliseconds](https://github.com/Floogen/SolidFoundations/wiki/Light-Property)

**Note:** Random values are recalculated after each successful call.

### RandomRange
Selects a random integer value between `Min` and `Max`.

**Note:** This **does not** accept decimal values (1.0, 1.1, etc.)

Example usage
```jsonc
...
"DrawLayers": [
  {
    ...
    "Sequences": [
      {
        "Frame": 0,
        "Duration": {
          "RandomRange": {
            "Min": 2000,
            "Max": 5000
          }
        }
      },
      {
        "Frame": 1,
        "Duration": 250
      },
      {
        "Frame": 2,
        "Duration": 250
      },
      {
        "Frame": 3,
        "Duration": 250
      }
    ]
  }
]
```

### RandomValue
Selects a random value from a given list.

**Note:** This **does** accept decimal values (1.0, 1.1, etc.) and other values such as strings ("test", "123", etc.)

Example usage
```jsonc
...
"DrawLayers": [
  {
    ...
    "Sequences": [
      {
        "Frame": 4,
        "Duration": {
          "RandomValue": {
            "Values": [0, 5000, 15000]
          }
        }
      }
    ]
  }
]
```

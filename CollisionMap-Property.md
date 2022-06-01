`CollisionMap` are an ASCII text block which indicates which of the building's tiles the players can walk onto, where each character can be X (blocked) or O (passable). By default, all tiles are not passable (X).

**Note:**  Each "row" of the `CollisionMap` should be separated by a newline `\n` character.

The `Size` property determines the "height" and "width" of the `CollisionMap`:
```jsonc
{
  "Name": "Worn Down Building",
  "Description": "...",
  "DrawShadow": false,

  "Size": {
    "X": 7,
    "Y": 3
  },
  "CollisionMap": "XXXXXXX\nXXXXXXX\nXXXXXXX"
}
```

You can see that the `Size` above uses a value of 7x3, requiring 7 `X` or `O` per "row". As it is 3 tiles wide, two newlines `\n` are required.

Another example, this time making an entrance passable for the "Worn Down Building" example:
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
}
```

The above allows for players to walk along the Y-axis, through the awning on the left side.

The image for reference:

![](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Examples/%5BSF%5D%20Example%20Pack/Buildings/Worn%20Down%20Building/building.png)
The framework supports i18n translations added via the content pack.

It is recommended to read the [Stardew Valley's Wiki](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Translation) page on adding translations to content packs before proceeding.

## Adding i18n
To add add i18n support to your Solid Foundations content pack, you will need create a folder labelled `i18n` underneath your content pack's parent folder.

Example:
```
[SF] Example Pack
├── manifest.json
│
├── i18n
│   └── default.json
│
├── Buildings
│   ├── Camping Tent
│   │   ├── building.json
│   │   ├── building.png
│   │   ├── paint_mask.png
│   │   └── Skins
│   │       ├── custom_paint_mask.png
│   │       ├── example_skin_1.png
│   │       ├── SkinNamesCanBeAnything.png
│   │       └── other_skin_example.png
│   │
│   ├── Forge
│   │   ├── building.json
│   │   ├── building.png
│   │   └── Sprites
│   │       └── lava_animations.png
│   │
│   └── Warp Pad
│       ├── building.json
│       └── building.png
└── Interiors
    ├── CustomTent.tmx
    └── StripedTent.tmx
```

Under the `i18n` folder, you will need to create the `default.json` file, which will hold the default keys and values of the translatable text.

An example of a `default.json`:
```jsonc
{
  // Example usage of setting building names
  "Building.Name.Balloon": "Balloon",
  "Building.Name.ForgottenShrine": "Forgotten Shrine",

  // Exampel usage of setting building description
  "Building.Description.Balloon": "This is a balloon.",
  "Building.Description.ForgottenShrine": "A long forgotten shrine.",

  // Dialogues
  "Dialogue.Questions.ForgottenShrine.FavoriteColor": "What is your favorite color, @?",
  "Dialogue.Responses.ForgottenShrine.OffYouGo": "Right, off you go"
}
```

The `"example.translation.string"` value is the key, which will be shared across the different translation files (such as `ko.json`).

For more details on configuring the i18n files or adding translation, see the [Stardew Valley's Wiki](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Translation).

## Using i18n
To use the translatable text, simply add the key's value to the supported properties values.

For example, you can set the `Name` and `Description` properties within `building.json`:
```jsonc
{
  "Name": "Building.Name.ForgottenShrine",
  "Description": "Building.Description.ForgottenShrine",
}
```

## Unsupported Properties
These are the properties that are currently not supported for i18n translations.
* `DefaultAction` (`DefaultSpecialAction` is supported)
* `ActionTiles.Action` (`ActionTiles.SpecialAction` is supported)
* `EventTiles.Action` (`EventTiles.SpecialAction` is supported)
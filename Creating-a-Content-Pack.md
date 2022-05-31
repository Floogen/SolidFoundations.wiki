A content pack for **Solid Foundations** (SF) allows mod authors to create custom buildings with the following benefits:
* ...

Solid Foundations content packs are compatible with other SF packs, meaning you can have as many custom buildings as you would like!

### Getting Started
It is highly recommended to utilize the [SMAPI command](https://github.com/Floogen/SolidFoundations/wiki/SMAPI-Commands#reloading) `sf_reload` while building your Solid Foundations content pack. This allows for reloading your content pack while you're playing Stardew Valley, skipping the need to restart the game for every change you make.

### TL;DR Edition
1. Create a parent folder with the content pack's name.
2. Create and fill in `manifest.json` as a [content pack](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest).
3. Create a `Buildings` folder, add it under the content pack's main folder.
4. Create a sub-folder under `Buildings` with the name of the building.

    a. The name of the folder(s) under `Accessories` do not matter.
5. Create a `building.json` under the created sub-folder, using the required fields [found here](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties).
6. Create a `building.png` under the same sub-folder.
7. Optionally create a `Skins` folder under the created sub-folder. See the [building skins]() section for more details.

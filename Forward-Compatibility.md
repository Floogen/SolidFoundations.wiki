Solid Foundations was built with the idea of being forward compatible with the upcoming [custom building changes in Stardew Valley v1.6](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_buildings). This means any changes made during the alpha/beta stages of SDV v1.6 will be backported into the Solid Foundations framework, in order to ensure SF custom buildings remain compatible after the update.

The framework may experience changes in its required structure or logic, in order to match against any changes made in SDV's v1.6 alpha/beta. Any breaking changes will be worked around to prevent existing SF packs from breaking.

Some features will not be backported, either due to limitations of the framework or being out of scope for the required changes needed to backport the feature. The properties [affected can be found here](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties#properties-not-backported).

&nbsp;
# What does Forward Compatibility really mean?
By matching the upcoming custom building changes in Stardew Valley v1.6, Solid Foundations helps ensure that any SF packs made will be compatible with the game's v1.6 update.

This means after SDV's v1.6 update, mod authors could potentially convert their SF packs to use [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915) instead. This comes at the loss of being able to utilize the [extra features](https://github.com/Floogen/SolidFoundations/wiki/Building-Properties) offered by Solid Foundations, however.

Solid Foundations (and any packs made for it) will still work after the game update, so converting is not required unless desired.

**Note:** Any changes made during the SDV v1.6 alpha/beta may result in some SF packs not being truly forward compatible, though unlikely to happen. The SF packs will still work with Solid Foundations (barring any breaking changes), but may require additional changes to be converted to use Content Patcher or some other route to insert the custom buildings.
# What does Solid Foundations's API do?
The API allows mod authors to hook into the [Broadcast](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Broadcast) `SpecialAction`, enabling SMAPI mods to integrate with custom buildings to add interesting behaviors.

The API also contains other events and methods that can be used to modify, check and perform other actions on custom buildings.

## Connecting to the API
To utilize [Solid Foundations's API](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Framework/Interfaces/Internal/Api.cs), you will need to create a SMAPI mod. Next you'll need to [download the latest version]() of Solid Foundations and add it to your mod folder. 

If using the `BroadcastSpecialActionTriggered` event, you'll need to add a reference to the downloaded `SolidFoundations.dll` in Visual Studio by right clicking "Dependencies" and selecting "Add Project Reference".

![](https://imgur.com/7j8Ot1C.png)

Lastly, you'll want to right click the imported reference `SolidFoundations` and click "Properties". In the aforementioned "Properties" window, set the "Copy Local" to "No".

![](https://imgur.com/92MdUyL.png)

You can more details on [Stardew Valley's wiki](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Integrations#Using_an_API).

## Using the API
Once you've connected to the API, you can simply hook into any of the events and methods found in the interface.

For example, hooking into the `BroadcastSpecialActionTriggered` event allows mod authors to detect when the [Broadcast](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Broadcast) `SpecialAction` is called:
```csharp
using SolidFoundations.Framework.Interfaces.Internal;

public void HookIntoAPI()
{
    var api = Helper.ModRegistry.GetApi<IApi>(this.ModManifest.UniqueID);
    api.BroadcastSpecialActionTriggered += OnBroadcastTriggered;
}

private void OnBroadcastTriggered(object sender, IApi.BroadcastEventArgs e)
{
    // Showing available properties from IApi.BroadcastEventArgs
    var buildingId = e.BuildingId;
    var buildingObject = e.Building;
    var farmerObject = e.Farmer;
    var tileWhereTriggered = e.TriggerTile;
    var sentMessage = e.Message;

    // Do stuff
}
```

## Usage notes
The `BroadcastSpecialActionTriggered` event returns several properties, including the building itself, which can be seen via [BroadcastEventArgs](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Framework/Interfaces/Internal/Api.cs).
# What does Solid Foundations's API do?
The API allows mod authors to hook into the [Broadcast](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Broadcast) `SpecialAction`, enabling SMAPI mods to integrate with custom buildings to add interesting behaviors.

## Connecting to the API
To utilize Solid Foundations's API, you will need to create a SMAPI mod. From there, copy [Solid Foundations API's interface](https://github.com/Floogen/SolidFoundations/blob/development/SolidFoundations/Framework/Interfaces/Internal/Api.cs) to your project.

You can find more detailed instructions on [Stardew Valley's wiki](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Integrations#Using_an_API).

## Using the API
Once you've connected to the API, you can simply hook into any of the events and methods found in the interface.

For example, hooking into the `BroadcastSpecialActionTriggered` event allows mod authors to detect when the [Broadcast](https://github.com/Floogen/SolidFoundations/wiki/Special-Actions#Broadcast) `SpecialAction` is called:
```csharp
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
BruTile is a library that helps you to access tile services for mapping like OpenStreetMap and many others. 

BruTile does not display those tiles. You need to use a mapping library like SharpMap, ArcBruTile or Mapsui or write your own code to display tiles. 

What BruTile does is:

1. Helps to construct a tile source, an object that has all information about a tile service.
2. Given a certain map extent and a map resolution (units per pixel) it calculates which tiles you need.
3. Helps you fetch those tiles.

### First you need to add the BruTile NuGet package
In your project add BruTile from the NuGet. Use the package manager tools in Visual Studio or Xamarin Studio or add it from the package manager console:
```
PM> install-package BruTile 
```

### 1) Create a tile source
```c#
// This is an example that creates the OpenStreetMap tile source:
var tileSource = new HttpTileSource(new GlobalSphericalMercator(0, 18),
    "http://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",
    new[] {"a", "b", "c"}, "OSM");
```
### 2) Calculate which tiles you need
```c#
// the extent of the visible map changes but lets start with the whole world
var extent = new Extent(-20037508, -20037508, 20037508, 20037508);
var screenWidthInPixels = 400; // The width of the map on screen in pixels
var resolution = extent.Width / screenWidthInPixels;
var tileInfos = tileSource.Schema.GetTileInfos(extent, resolution);
```

### 3) Fetch the tiles from the service
```c#
var tiles = new Dictionary<TileInfo, byte[]>();
foreach (var tileInfo in tileInfos)
{
    tiles[tileInfo] = tileSource.GetTile(tileInfo);
}
```
### 4) Try other tile sources

You can easily create an `ITileSource` for a number of predefined tile servers with single line statements like:

```c#
            var tileSource1 = KnownTileSources.Create(KnownTileSource.OpenStreetMap);
            var tileSource2 = KnownTileSources.Create(KnownTileSource.BingAerial);
            var tileSource3 = KnownTileSources.Create(KnownTileSource.BingHybrid);
            var tileSource4 = KnownTileSources.Create(KnownTileSource.StamenTonerLite);
            var tileSource5 = KnownTileSources.Create(KnownTileSource.EsriWorldShadedRelief);
```
The predefined tile sources are defined in a single file. Take a look at that file [here](https://github.com/BruTile/BruTile/blob/master/BruTile/Predefined/KnownTileSources.cs) to learn how you could create any tile source.



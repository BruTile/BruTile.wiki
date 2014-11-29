BruTile is a library that helps you to access map tile services like OSM and many others. 

BruTile does not display those tiles. You need to:Use a mapping library like SharpMap, ArcBruTile or Mapsui or write your own code to display tiles. 

What BruTile does is:
- Helps you to construct a tile source, an object that has all information about a tile service.
- Given a certain map extent and a map resolution (units per pixel) it calculates which tiles you need.
- Helps you fetch those tiles 

# 1) Add the BruTile NuGet package
In your project add BruTile from the NuGet. Use the package manager tools in Visual Studio or Xamarin Studio or add it from the package manager console:
```
PM> install-package BruTile 
```

# 2) Create a tile source
This is an example of the open street map tile source:

    var tileSource = new HttpTileSource(new GlobalSphericalMercator(0, 18),
        "http://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",
        new[] {"a", "b", "c"}, "OSM")

# 3) Calculate which tiles you need

    var extent = new Extent(-20037508.3427, -20037508.3427, 20037508.3427, 20037508.3427);
    var screenWidthInPixels = 400; // The width of your visual map on screen in pixels
    var resolution = extent.Width / screenWidthInPixels;
    var tileInfos = tileSource.GetTilesInView(extent, resolution);

# 4) Fetch the tiles from the service

    var tiles = new Dictionary<TileInfo, byte[]>();
    foreach (var tileInfo in tileInfos)
    {
        tiles[tileInfo] = tileSource.Provider.GetTile(tileInfo);
    }
   



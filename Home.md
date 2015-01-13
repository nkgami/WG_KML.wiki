Welcome to the WG_KML wiki!

## WG_KML Class Usage

This is an example using viewcontroller: Viewcontroller.m

First of all, you need to import header files.

```objective-C
#import "ViewController.h"
#import "WhirlyGlobeComponent.h"
#import "KML.h" //from iOS-KML-Framework
#import "WG_KML.h" //from my class
```
Then in the imprementation section, add ViewController and WG_KML.

If you want to show the base layer of the Earth ground, you also need to add MaplyQuadImageTilesLayer.

```objective-C
@implementation ViewController
{
WhirlyGlobeViewController * theViewC;
WG_KML *wg_kml;
MaplyQuadImageTilesLayer * aerialLayer;
}
```
Next, in the ViewDidLoad Section, initialize theViewC.

```objective-C
theViewC = [[WhirlyGlobeViewController alloc] init];
[self.view addSubview:theViewC.view];
theViewC.view.frame = self.view.bounds;
[self addChildViewController:theViewC];
theViewC.delegate = self;
```

If you want to show the ground of the Earth for the base layer, you can use OSM Data like this:

```objective-C
NSString *baseCacheDir = [NSSearchPathForDirectoriesInDomains
													(NSCachesDirectory, NSUserDomainMask, YES) objectAtIndex:0];
NSString *aerialTtileCacheDir = [NSString stringWithFormat:@"%@_myTiles/",baseCacheDir];
int maxZoom = 18;
MaplyRemoteTileSource *tileSource = [[MaplyRemoteTileSource alloc] initWithBaseURL:@"http://otile1.mqcdn.com/tiles/1.0.0/sat/" ext:@"png" minZoom:0 maxZoom:maxZoom];
tileSource.cacheDir = aerialTtileCacheDir;
aerialLayer = [[MaplyQuadImageTilesLayer alloc] initWithCoordSystem:tileSource.coordSys tileSource:tileSource];
[theViewC addLayer:aerialLayer];
```

After initialize theViewC and aerialLayer, create WG_KML instance: wg_kml and set theViewC to wg_kml.

``` objective-C
wg_kml = [[WG_KML alloc]init];
wg_kml.theViewC = theViewC;
```
Now, You can show your kml on the globe.

To use the local file in your project,

``` objective-C
wg_kml.filePath = [[NSBundle mainBundle] pathForResource:@"sample" ofType:@"kml"];
[wg_kml loadicons]; //show placemark icon on your globe
```
If the file is kmz, do like this:

``` objective-C
wg_kml.filePath = [[NSBundle mainBundle] pathForResource:@"sample8" ofType:@"kmz"];
[wg_kml loadkmz]; //unzip kmz to temporary and set file path
[wg_kml loadgroundoverlay]; // show groundoverlays
```

You can also download kml or kmz from the Internet.

```objective-C
NSString *inputURL = @"http://www.example.org/sample.kml"; //download url
if([wg_kml download:inputURL] == 0){ //success to download
	[wg_kml loadpolys]; //load polygons
}
```

Networklink is also available. You can get all linked files recursively.

```objective-C
[wg_kml loadnetworklinks]; //download all linked files recursively
[wg_kml loadicons]; //load all icons from all of downloaded file
```

### Showing methods in WG_KML

* loadicons (Placemark icon)
* loadlines (LineString)
* loadpolys (Polygon)
* loadgroundoverlay (GroundOverlay)

### Notice

* This class does not support the altitude value in the coordinate.
* Please be sure that some KML files are too big to show on mobile devices.


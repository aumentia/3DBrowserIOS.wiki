This plugin adds a radar to the Browser view that displays the position (orientation & distance) of the POIs around the user.

To use this framework (** ARBrowser3DRadar.framework**), follow the next steps:

* Add to your project: ** ARBrowser3DRadar.framework** and **resources.bundle**.
* Import the **< ARBrowser3DRadar/PoiRadarController.h>** file in the ViewController.h:

```objective-c
    #import <ARBrowser3DRadar/ARBrowser3DRadar.h>;
```
* Create a PoiRadarController instance and an array to save the POIs that will be added to the Browser:

```objective-c
    @interface ViewController ()
    {
    ...
    // Radar Plugin
    PoiRadarController *_radarController;
     
    NSMutableArray *_poisArray;
    ...
    }
```

* Initialize the array of POIs and configure the _radarController:

```objective-c
    - (void)viewWillAppear
    {
    ...
    // Radar
    _poisArray = [[NSMutableArray alloc] init];
     
    [self setupRadar];
    ...
    }
```

where:

```objective-c
    - (void)setupRadar
    {
        if (_radarController == nil)
        {
            _radarController = [[PoiRadarController alloc] initWithKey:@&quot;cffd9090c2d30af63325a5e4faeb795edd8bf12d&quot;];
             
            UIImage* radarImage;
             
            if(UI_USER_INTERFACE_IDIOM() == UIUserInterfaceIdiomPhone)
            {
                radarImage = [UIImage imageNamed:@&quot;resources.bundle/iPhoneRadar.png&quot;];
            }else{
                radarImage = [UIImage imageNamed:@&quot;resources.bundle/iPadRadar.png&quot;];
            }
             
            [_radarController.view setFrame:CGRectMake(self.view.frame.origin.x + 10, self.view.frame.origin.y + 10, radarImage.size.width, radarImage.size.height)];
             
            [_radarController setRadarImage:radarImage];
             
            [_radarController setPoiImage:[UIImage imageNamed:@&quot;resources.bundle/poi.png&quot;]];
            [_radarController setPoiImageSelected:[UIImage imageNamed:@&quot;resources.bundle/poiSelected.png&quot;]];
            [_radarController setNorthImage:[UIImage imageNamed:@&quot;resources.bundle/northRadar.png&quot;]];
             
            [self.view addSubview:_radarController.view];
        }
    }
```

* Each time you add / remove POI/s you will need to refresh the radar in order to update it.

```objective-c
    -(void) refreshPois
    {
        @synchronized(self)
        {
            [_radarController setPoisArray:_poisArray];
            [_radarController reset];
            [_radarController refresh];
        }
    }
```
* The radar plugin needs the user location’s information in order to display properly the POIs, so set the CLLocation instance:

```objective-c
    /**
    * @brief Set CLLocation instance
    *
    * @param userLocation: location instance
    */
     
    - (void)setUserLocation:(CLLocation *)userLocation;
```

* Once the Location Manager has been added, retrieve the heading ( CLHeading ) and set it to the radar instance:

```objective-c
    /**
    * @brief Set CLLocation instance
    *
    * @param userLocation: location instance
    */
    - (void)setUserLocation:(CLLocation *)userLocation;
```

* When the browser returns a selected POI (i.e. “poisInView” function) the user can set the selected POI in the radar view.

```objective-c
    - (void)poisInView:(NSMutableArray *)poisArray
    {
    [_radarController setSelectedPoi:currentSelectedPOI];
     
    [_radarController refresh];
    ...
    }
```
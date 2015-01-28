Before explaining how to add and remove POIs lets briefly describe the Poi’s structure and properties. We have a parent class (**Poi.h**) described below:

```objective-c
@interface Poi : NSObject
{
    @public
     
    /**
     @brief _altitude: Height of the poi. Values between -90 and 90.
     */
    CGFloat _altitude;
     
    /**
     @brief _location: coordinates of the poi
     */
    CLLocation* _location;
     
    /**
     @brief _uId: unique ID of the POI
     */
    NSInteger _uId;
     
    /**
     @brief _poiSize: POI size
     */
    CGFloat _poiSize;
}
```

2D POI and 3D POIs inherits from this the general POI class.

## Add POIs

When adding POIs to the browser you can either specify their unique id or just add it and the system will automatically assign them ids for you. You can add POIs in run time without refreshing the whole list.

```objective-c
// Add POI. The system will generate and return an unique ID.
[my3dBrowser add:poi];
 
// Add POI with ID specified by the user.
[my3dBrowser add:poi withId:23];
```

### Add POI 2D

You can set any kind of texture (**local** or from **URL**) or even an **UIView snapshot**.

```objective-c
// Local resources or URL
-(void)setTextureSelectionPath:(NSString*)textureSelectionPath;
-(void)setTextureNonSelectionPath:(NSString*)textureNonSelectionPath;
 
// UIView
- (void)setTextureSelectionPathFromView:(UIView*)view;
- (void)setTextureNonSelectionPathFromView:(UIView*)view;
```

Here below you can see how to add a 2D POI:

```objective-c
// 1
Poi2D* poi = [[Poi2D alloc] init];
 
// 2
[poi setTextureSelectionPath:@"Knight_fullbody.png"];
[poi setTextureNonSelectionPath:@"Knight_fullbody.png"];
 
// 3
poi.altitude = 0;
 
// 4
poi.selectedAlpha = .9;
poi.notSelectedAlpha = .5;
 
// 5
poi.poiSize = 2;
 
// 6
[poi setLocation:location];
 
// 7
[my3dBrowser add:poi];
```

1. Alloc and init a Poi2D.
1. Set POI texture on selection / not selection. This texture can be downloaded from an url.
1. Set altitude (height) of the POI (variable between 90 degrees and -90)
1. Set POI alpha on selection / not selection
1. Set POI size
1. Set POI location.
1. Add the POI.

### Add POI 3D

The 3D POIs are 3D scenes / animations exported from 3D Max or Maya using our plugins.
Poi3D is the class that represents those 3D POIs:

```objective-c
@interface Poi3D : Poi
{
    @public
     
    /**
     @brief _pathEAD: list of animations of the POI
     */
    NSString *_pathEAD;
     
    /**
     @brief _playAnimationOnStart: play animation just when adding the POI
     */
    BOOL _playAnimationOnStart;
     
    /**
     @brief _poiCam: POI initial lookAt: facing the camera, pointing the camera or default as the artist design it
     */
    poi_camera _poiCam;
    
}
```

Here below you can see how to add a 3D Poi:

```objective-c
//1
Poi3D* poi = [[Poi3D alloc] init];
 
// 2
poi.playAnimationOnStart = YES;
 
// 3
poi.altitude = 0;
 
// 4
poi.poiSize = 2;
 
// 5
poi.poiCam = POINTING_CAMERA;
 
// 6
[poi setLocation:location];
 
// 7
poi.pathEAD = @”data/Models/pois/tv/television.EAD”;
 
// 8
[my3dBrowser add:poi];
```

1. Alloc and init a Poi3D.
1. Set whether the animation starts from the beginning or not.
1. Set altitude (height) of the POI (variable between 90 degrees and -90)
1. Set POI’s size
1. Configure POI’s initial camera look at.
1. Set the POI’s location.
1. Set exported 3D scene / animation.
1. Add POI.

## Remove POIs

* you can remove POIs on runtime.

```objective-c
    -(BOOL)remove:(Poi*)poi;
```

    This function has as input parameter the POI that you want to remove. It returns YES if the POI has been successfully removed.

```objective-c
    [my3dBrowser remove:poi];
```
     
* You can also remove a POI specifying its unique id rather than the pointer to the object itself.

```objective-c
    -(BOOL) removePoiWithId:(NSInteger)uId;
```

    This function has as input parameter the ID of POI you want to remove. It returns YES if the POI has been removed.

```objective-c
    [my3dBrowser removePoiWithId:23];
```
     
* You can remove all the POIs added:

```objective-c
    -(void)removeAllPois;
```

```objective-c
    [my3dBrowser removeAllPois];
```
The is another type of POI called “**PoiSelectionModel**“. This POI is a 3D POI that moves between two consecutive selected POIs.

```objective-c
/**
 @brief Represents special type of 3D POI used to represent animation between POIs selected
 */
@interface PoiSelection : Poi3D {
    /**
     @brief _animationSpeed: transition speed
     */
    NSInteger       _animationSpeed;
    
    /**
     @brief _followPath: if true the animation POI follows line between points, if false, the animation POI just appear over the target POI
     */
    BOOL            _followPath;
     
    /**
     @brief _animMode: animation mode. Modes available {@link PoiSet.animationMode}
     */
    animationMode   _animMode;
     
    /**
     @brief _isAnimationMoving: if animMode is not OFF, the POI will move from initial position to final position following a straight line.
     * This flags is set to YES will the POI is moving.
     */
    BOOL            _isAnimationMoving;
     
}
```

In order to add it and remove it you can use the following API functions:

```objective-c
-(BOOL)setPoiSelectionModel:(NSString*)modelPath withPOICamera:(poi_camera)poiCam withAnimMode:(animationMode)animMode withAnimSpeed:(NSInteger)animSpeed followPath:(BOOL)followPath;
 
-(BOOL)removePoiSelectionModel;
```

Let’s review the PoiSelectionModel configuration parameters:

## Selection POI Camera Mode

There are several camera modes that define the LookAt behavior of the Selection POI camera:

```objective-c
typedefenum
 
{
 
FACING_CAMERA,
 
POINTING_CAMERA,
 
NONE,
 
FACING_SELECTED_POI,
 
FACING_SELECTED_POI_WHILE_MOVING,
 
FACING_ORIGIN_POI,
 
FACING_ORIGIN_POI_WHILE_MOVING
 
}poi_camera;
```

To set the camera mode use the following function:

```objective-c
/**
* @brief Set selection POI camera Mode
* @param poi_camera: @link poi_camera type
*/
 
- (void)setSelectionPoiCam:(poi_camera)poiCam;
```

## Animation Mode

When the poiSelectionModel moves between 2 POIs, you can decide whether the POI is playing its animation while moving, all the time or not playing it at all.

```objective-c
typedefenum {
 
ANIM_ON,
 
ANIM_OFF,
 
ANIM_ON_WHILE_MOVING
 
}animationMode;
```

Use this function to set the Animation Mode:

```objective-c
/**
* @brief Set selection POI animation Mode
* @param animationMode: @link animationMode type
*/
 
- (void)setSelectionAnimationMode:(animationMode)animMode
```

## Animation Speed and Follow Path

You can also configure the PoiSelectionModel speed while moving between the 2 POIs but also define if you want it follows the 3D rect between the 2 POIs or just appear on the second one position.
Use these functions to adjust the behaviour you wish:

```objective-c
/**
* @brief Set selection POI speed
* @param animSpeed: from fast (1) to slow (10)
*/
 
- (void)setSelectionPoiSpeed:(NSInteger)animSpeed;
 
/**
* @brief Set whether the selection POI follows the 3D rect (path) between POIs
* @param followPath: YES to follow the path, NO otherwise
*/
 
- (void)setSelectionPoiFollowPath:(BOOL)followPath;
```
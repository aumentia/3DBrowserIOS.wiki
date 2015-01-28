The user can interact with the 3D POIs in the browser. The 3D POIs can be rotated with gesture events but they will not change their position or their size.

To add gesture support, follow these steps:

1. Add the rotation gesture after initialising the browser
1. Add the function to manage the Gesture Events
1. Rotate 3D POI

## Add gestures

Include the following class member:

```objective-c
@interface ViewController ()
 
{
...
   // Gestures
   UIRotationGestureRecognizer *_rotationRecognizer;
...
}
```

Add the **UIGestureRecognizerDelegate** in the ViewController.h

```objective-c
@interface ViewController : UIViewController&lt;CLLocationManagerDelegate, EDBrowserProtocol, UIGestureRecognizerDelegate, UIAccelerometerDelegate&gt;
```

And call the function that will add the gesture event:

```objective-c
- (void)viewWillAppear
{
...
   [self addGestureEvents];
...
}
```

where:

```objective-c
   - (void)addGestureEvents
{
    // PAN
    if(_panRecognizer == nil)
    {
        _panRecognizer = [[UIPanGestureRecognizer alloc] initWithTarget:self action:@selector(move:)];
        [_panRecognizer setMinimumNumberOfTouches:1];
        [_panRecognizer setMaximumNumberOfTouches:1];
        [_panRecognizer setDelegate:self];
        [self.view addGestureRecognizer:_panRecognizer];
    }
     
}
```

## Handle Gesture Events and move 3D POI

Each PAN event will call our rotation function and we will set the UIPanGestureRecognizer instance to the browser:

```objective-c
-(void)move:(UIPanGestureRecognizer *)recognizer
{
   // Rotate 3D POI
   [my3dBrowser spin3DPOI:recognizer];
}
```

## Remove Gesture Events

When the ViewController holding the browser is no longer displayed, the user should remove the gestures in order to release the memory:

```objective-c
- (void)removeGestures
{
   NSArray* gesturesArr = [self.view gestureRecognizers];
 
   if ([gesturesArr count] &gt; 0)
   {
       [self.view removeGestureRecognizer:_rotationRecognizer];
   }
}
```
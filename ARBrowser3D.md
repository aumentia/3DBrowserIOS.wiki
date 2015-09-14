## Add the ARBrowser3D

Import the **ARBrowser3D Framework** and its protocol. We need to set up the LocationManager as well:

```objective-c
#import <UIKit/UIKit.h>
 
#import <ARBrowser3D/ARBrowser3D.h>
 
@interface ViewController : UIViewController <EDBrowserProtocol, CLLocationManagerDelegate>
{
     CLLocationManager *locationManager;
}
 
@property (nonatomic, strong) CLLocationManager *locationManager;
 
@end
```

* Set the ViewController.m **File Type** to **Objective C++ source**

![](https://s3-us-west-1.amazonaws.com/aumentia/wiki/browser/docu12.png)

* In ViewController.m, create a class member **my3dBrowser** of type **_DBrowser**:

```objective-c
@interface ViewController ()
{
     // Browser instance
     _DBrowser *my3dBrowser;
}
```

* In the **ViewWillAppear**, init the browser, set its delegate, set its background transparent and add it to the view.** We will add the the browser over the camera**. The **License Key** is related to the bundle id, in this case **com.aumentia.browser3d.HelloBrowser3D**

```objective-c
// Initialise
my3dBrowser = [[_DBrowser alloc] initBrowser: CGRectMake(0,  0,  self.view.bounds.size.width,  self.view.bounds.size.height)  withKey:@”627a859b970b7d2cbb337e99ada9610f13ae1b64″ setDebug:NO];
 
// Delegate
[my3dBrowser setDelegate:self];
 
// Transparent brackground
[my3dBrowser setBackgroundColor:[UIColor clearColor]];
 
// Add view
[self.view addSubview:my3dBrowser];
[self.view bringSubviewToFront:my3dBrowser];
```

##  Add Camera

The engine provides the 3D view that renders the POIs, but you will need to add your own camera view to create the Augmented Reality experience.

### Add CaptureSessionManager

* Include CaptureSessionManager.h and CaptureSessionManager.m in your project. Those files control the camera and can be found in the **HelloBrowser3D sample**. Be sure the files are properly added (_BuildPhases → Compile Sources_).

![](https://s3-us-west-1.amazonaws.com/aumentia/wiki/browser/docu13.png)

* Import the **CaptureSessionManager** header in ViewController.m

###  CaptureSessionManager and UIView

* Include the class members _captureManager and _cameraView.

```objective-c
@interface ViewController ()
{
     // Browser instance
     _DBrowser *my3dBrowser;
 
     // Camera
     CaptureSessionManager *_captureManager;
     UIView *_cameraView;
}
 
@end
```

* Init and configure capture manager.

```objective-c
// init capture manager
_captureManager = [[CaptureSessionManager alloc] init];
 
// set video streaming quality
_captureManager.captureSession.sessionPreset = AVCaptureSessionPresetMedium; //480×360
 
[_captureManager setOutPutSetting:[NSNumber numberWithInt:kCVPixelFormatType_32BGRA]]; //kCVPixelFormatType_420YpCbCr8BiPlanarVideoRange
 
[_captureManager addVideoInput:AVCaptureDevicePositionBack]; //AVCaptureDevicePositionFront / AVCaptureDevicePositionBack
 
[_captureManager addVideoOutput];
 
[_captureManager addVideoPreviewLayer];
 
CGRect layerRect = self.view.bounds;
 
[[_captureManager previewLayer] setOpaque: 0];
 
[[_captureManager previewLayer] setBounds:layerRect ];
 
[[_captureManager previewLayer] setPosition:CGPointMake( CGRectGetMidX(layerRect), CGRectGetMidY(layerRect) ) ];
```

* Create a view, on which you attach the AV Preview layer

```objective-c
_cameraView = [[UIView alloc] initWithFrame:self.view.bounds];
[[_cameraView layer] addSublayer:[_captureManager previewLayer]];
 
// add the view we just created as a subview to the View Controller’s view
[self.view addSubview: _cameraView];
```

* Start the capture session:

```objective-c
[self performSelectorInBackground:@selector(start_captureManager) withObject:nil];
```

where

```objective-c
– (void)start_captureManager
{
     @autoreleasepool
     {
          [[_captureManager captureSession] startRunning];
     }
}
```

## Add Motion Manager

The Browser uses internally the motion manager to rotate the trackball camera and face the corresponding direction. The developer must create its own instance and set it in the engine.

```objective-c
@interface  ViewController ()
 
{
...
 
// Motion
CMMotionManager *motionManager;
 
...
}
```

* Init Motion Manager and set the instance to the Browser:

```objective-c
- (void)viewWillAppear
 
{
...
 
// Init motiong
[self initMotionManager];
 
[my3dBrowser setMotionManager: motionManager];
 
...
}
```

where:

```objective-c
- (void)initMotionManager
 
{
    if (motionManager == nil)
    {
        // Set up MotionManager
        motionManager = [[CMMotionManager alloc] init];
 
        motionManager.showsDeviceMovementDisplay = YES; //calibration popup
 
        motionManager.accelerometerUpdateInterval = 1.0 / kAccelerometerFrequency; // 100Hz
 
        motionManager.deviceMotionUpdateInterval = 1.0 / kAccelerometerFrequency;
 
        [motionManager startAccelerometerUpdates];
 
        [motionManager startDeviceMotionUpdatesUsingReferenceFrame:CMAttitudeReferenceFrameXMagneticNorthZVertical];
    }
}
```
## Create and configure the project

### Copy the resources.bundle
Drag and drop the resources.bundle from the SDK folder 

* Frameworks
  * resources.bundle

to the project navigation view under Frameworks folder.
In those bundles you can replace the images and with that to **customize the UI** (radar, popups, etc…)
Make sure the “_copy the items into destination’s group folder (if needed)_” checkbox  is selected. Always do this to keep all the necessary files in the same folder.

<br/>

![](https://s3-us-west-1.amazonaws.com/aumentia/wiki/browser/docu5.png)

### Adding 2D POIs to the ARBrowser3D

The POIs 2D icons can be added within the project resources or loaded dynamically from any url. In this sample, drag and drop them to **Assets** folder:

* Assets
  * Knight_fullbody.png
  * Transformer_alpha.png
  * Tv_alpha.png
  * Viking_alpha.png
  * Zombie.png
<br/>
![](https://s3-us-west-1.amazonaws.com/aumentia/wiki/browser/docu6.png)

### Adding 3D POIs to the ARBrowser3D

Search for the **data** folder under Framework  and add it into your project and select “_Create folder references for any added folders_“.

<br/>

![](https://s3-us-west-1.amazonaws.com/aumentia/wiki/browser/docu7.png)

<br/>

![](https://s3-us-west-1.amazonaws.com/aumentia/wiki/browser/docu8.png)

### Add the following frameworks

Click on the project icon in the project navigator view, and under **Build Phases tab**, add each framework by clicking on the + button in the **Link Binary With Libraries** forum.

*     CoreMedia.framework
*     AVFoundation.framework
*     CoreVideo.framework
*     CoreFoundation
*     CoreMotion.framework
*     CoreLocation.framework
*     QuartzCore.framework
*     OpenGLES.framework
*     MediaPlayer.framework
*     MessageUI.framework
*     UIKit.framework
*     Foundation.framework
*     CoreGraphics.framework

Add the **ARBrowser3D.framework **from the SDK folder

* Frameworks/
  * ARBrowser3D.framework

Add the **ARBrowser3DRadar.framework** from the SDK folder

* Frameworks/
  * ARBrowser3DRadar.framework


### Deactivate PNG Compression

Deactivate iOS **PNG Compression**, that will prevent some PNG known issues.

1.     Click on the project icon in the project navigator view.
1.     Go to Build Settings.
1.     Search for PNG.
1.     Select NO at the Compress PNG Files option.

![](https://s3-us-west-1.amazonaws.com/aumentia/wiki/browser/docu101.png)

### Configure Apple LLVM compiler 

You have to set as Compiler Default the C++ Language Dialect and C++ Standard Library:

1.     Click on the project icon in the project navigator view.
1.     Go to Build Settings.
1.     Search for C++.
1.     Configure C++ Language Dialect and C++ Standard Library as Compiler Default.

![](https://s3-us-west-1.amazonaws.com/aumentia/wiki/browser/docu11.png)
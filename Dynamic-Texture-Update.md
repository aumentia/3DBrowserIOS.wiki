When the user adds a 2D Poi, he can set the POI’s texture on selection and on not selection. This texture may be an image from the project **resources**, an **UIView snapshot** set as an image or an **URL** to download an image.

```objective-c
Poi2D* poi = [[Poi2D alloc] init];
 
// Image from resources
[poi setTextureSelectionPath:@&quot;Knight_fullbody.png&quot;];
 
// URL that contains an image
[poi setTextureNonSelectionPath:@&quot;https://s3.amazonaws.com/aumentia/Tv_alpha.png&quot;];
 
// UIview  snapshot
[poi setTextureSelectionPathFromView:self.view];
```

You can change the textures at run time:

1. Set POI’s **new texture** on selection / not selection.
1. **Refresh** POI textures.

```objective-c
// 1
[poi setTextureNonSelectionPath:@&quot;Transformer_alpha.png&quot;];
 
// 2
[my3dBrowser refreshPoiTextures:poi;
```
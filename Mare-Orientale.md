[Examples](Examples)... [Limb regions](Limb%20regions)...  

* * *

## Table of Contents

* [Description](#description)</div>
* [Limb Profile](#limb-lrofile)</div>
* [Domes](#domes)</div>

## <a name="description"></a>Description

[Mare Orientale](http://the-moon.us/wiki/Mare%20Orientale) is an impact basin on the Moon's southwest limb, somewhat difficult to observe from Earth. This page illustrates some of the ways in which LTVT can be used to better understand the available images.  

_(click on the thumbnails to see full-sized LTVT screen shots)_  

## <a name="limb-profile"></a>Limb Profile

LTVT has some difficulty displaying limb profiles because it is limited by the assumption of a constant radius spherical Moon, and actual features can protrude beyond the assumed radius, giving them undefined longitudes.  

However, the registration of an image to control points during the LTVT calibration process does give an accurate measure of the original image's scale and orientation. This data is revealed in the Zoom and Rotation boxes if one loads a calibrated image using the _Display and original scale and orientation_ option.  

The following panel is a composite of 15 amateur images showing the appearance of the limb in the vicinity of Mare Orientale with a variety of librations. Each has been enlarged and rotated to a uniform zoom and orientation using a photo processing program and the data supplied by LTVT.  

[![external image Orientale_Composite.JPG?size=64](files/external-f998dccd50faad40160c77411cc5df73http://ltvt.wikispaces.com/file/thumbnail/Orientale_Composite.JPG?size=64 "external image Orientale_Composite.JPG?size=64")](http://ltvt.wikispaces.com/space/showimage/Orientale_Composite.JPG)  

The photographers are identified in the following Excel spreadsheet:  

[Orientale_Composite-Photo_Details.xls](files/Orientale_Composite-Photo_Details.xls)  

which also includes a function for calculating how far a specified feature is from disk center in each of the photos. The central part of Mare Orientale is generally rotating onto the lunar disk as one goes from the top of the sequence to the bottom. [Michael Theusner](http://www.muk.uni-hannover.de/~theusner/mond/), whose images are among those used here, has an interesting [animation](http://www.muk.uni-hannover.de/~theusner/mond/libration_20031014-19/animation_20031014-19_3.gif) (756 kb) showing the rotation from October 14 to October 19, 2003.  

The images used for the composite were selected because they were taken when the sun angle was high enough to completely illuminate the limb. When the sun angle is lower, and the far side of the basin is in shadow, Mare Orientale can appear as a cavity at the limb.  

## <a name="domes"></a>Domes

The GLR, a group of amateurs studying the geology of the Moon, has expressed [an interest](http://www.glrgroup.eu/old/domes/domefarside.htm) in two domes visible in the Lunar Orbiter images of [Lacus Veris](http://the-moon.us/wiki/Lacus%20Veris).  

The first three of following images show aerial views of this region as seen by Clementine, Lunar Orbiter and a rectified Earth-based image taken by Patricio Dominguez and privately circulated among the GLR group. A rectified version of this image prepared by Patricio with LTVT can be found in the [LPOD Photo Gallery](http://lpod.org/coppermine/displayimage.php?pos=-3647); however the original version does not seem to have been posted in a publicly accessible place.  

<table class="wiki_table">

<tbody>

<tr>

<td>[![external image Orientale_WarpedClem.JPG?size=64](files/external-a9e6b077eb037d58fd95b18777b13d54http://ltvt.wikispaces.com/file/thumbnail/Orientale_WarpedClem.JPG?size=64 "external image Orientale_WarpedClem.JPG?size=64")](http://ltvt.wikispaces.com/space/showimage/Orientale_WarpedClem.JPG)  
</td>

<td>[![external image Orientale_4181-4187H_composite.JPG?size=64](files/external-8eae87bf1365602c235e741b701ceb06http://ltvt.wikispaces.com/file/thumbnail/Orientale_4181-4187H_composite.JPG?size=64 "external image Orientale_4181-4187H_composite.JPG?size=64")](http://ltvt.wikispaces.com/space/showimage/Orientale_4181-4187H_composite.JPG)  
</td>

<td>[![external image Orientale_PatricioDominguez_aerial.JPG?size=64](files/external-d38624b29e5e70ac5472cbfa87ff1442http://ltvt.wikispaces.com/file/thumbnail/Orientale_PatricioDominguez_aerial.JPG?size=64 "external image Orientale_PatricioDominguez_aerial.JPG?size=64")](http://ltvt.wikispaces.com/space/showimage/Orientale_PatricioDominguez_aerial.JPG)  
</td>

<td>[![external image Orientale_PatricioDominguez_normal.JPG?size=64](files/external-2835e5784a28246f5efef976b24b6020http://ltvt.wikispaces.com/file/thumbnail/Orientale_PatricioDominguez_normal.JPG?size=64 "external image Orientale_PatricioDominguez_normal.JPG?size=64")](http://ltvt.wikispaces.com/space/showimage/Orientale_PatricioDominguez_normal.JPG)  
</td>

</tr>

</tbody>

</table>

The [Clementine](Clementine) image uses the Warped Clementine basemap, so the coordinates of the features (as seen from overhead) should be accurately represented. Two Lunar Orbiter [composite images](Lunar%20Orbiter%20Composites), LO-IV-181H and LO-IV-187H were registered to the Clementine image, and have been used to produce the second image, which uses LO-IV-187H for the upper part and LO-IV-187H. The final image shows Patricio's photo in its original format, but with the same horizontal scale as the first three images. On each of these, a set of prominent small features has been marked at fixed positions using the following dot file (the two domes of interest are labeled as "1" and "2"):  

[Orientale_Dome_Features.csv](files/Orientale_Dome_Features.csv)  

The feature positions and diameters were read from the Warped Clementine image and from the Lunar Orbiter images registered to it. Patricio's image was registered to foreground points. It will be noted that when plotted on Patricio's image, the dots applied by LTVT appear too far towards the limb. This is because the dots are placed assuming a constant radius spherical Moon, but the actual features are substantial below the assumed surface, making them appear closer to disk center when viewed from Earth. Hence the dots provide a good indication of the expected _horizontal_ position of the features; but the actual features are expected to be found "below" them along radial lines, by an amount dependent on how far they are below the assumed surface.  

Another problem that arises in trying to correlate the Earth-based image with the overhead views is that the lighting is not the same. In particular, the sun angle is lower in Patricio's image than in the ones acquired by Lunar Orbiter. The image on the left, below, shows the shadows observed in LO-IV-181H, and how they would be expected to lengthen in Patricio's image, based on the known height of the shadow-casting scarp. It appears that Dome 1 would be mostly in shadow (depending on how much it sticks up into the sunlight). The image on the left shows the shadows observed in LO-IV-187H, where they grow to in LO-IV-181H, and how they would be expected to cover Dome 2 in Patricio's image.  

<table class="wiki_table">

<tbody>

<tr>

<td>[![external image Orientale_Dome1_Predicted_Shadow.JPG?size=64](files/external-f4f03eb7454db714b3f4cd3010d43fd9http://ltvt.wikispaces.com/file/thumbnail/Orientale_Dome1_Predicted_Shadow.JPG?size=64 "external image Orientale_Dome1_Predicted_Shadow.JPG?size=64")](http://ltvt.wikispaces.com/space/showimage/Orientale_Dome1_Predicted_Shadow.JPG)  
</td>

<td>[![external image Orientale_Dome2_Predicted_Shadow.JPG?size=64](files/external-a8aec25b4656e07521287bd02c570fd0http://ltvt.wikispaces.com/file/thumbnail/Orientale_Dome2_Predicted_Shadow.JPG?size=64 "external image Orientale_Dome2_Predicted_Shadow.JPG?size=64")](http://ltvt.wikispaces.com/space/showimage/Orientale_Dome2_Predicted_Shadow.JPG)  
</td>

</tr>

</tbody>

</table>

Despite the fact that the domes of interest are expected to be mostly in shadow, it is possible to use LTVT to try to identify recognizable features in Patricio's image. In the following composite, an aerial view of LO-IV-187H has been placed above a screen shot of Patricio's image at the same scale. The red lines connect what are likely corresponding features, and the yellow ones show where the two domes lie at, or inside, the edge of the shadows.  

[![external image Orientale_4187H-Patricio_Correspondences.JPG?size=64](files/external-f8d00c2f6256ebb1c2361ddbc7f5b275http://ltvt.wikispaces.com/file/thumbnail/Orientale_4187H-Patricio_Correspondences.JPG?size=64 "external image Orientale_4187H-Patricio_Correspondences.JPG?size=64")](http://ltvt.wikispaces.com/space/showimage/Orientale_4187H-Patricio_Correspondences.JPG)  

* * *

This page has been edited 7 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Feb 23, 2009 5:58 pm</div>
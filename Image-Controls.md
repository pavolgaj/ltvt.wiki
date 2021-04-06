[LTVT function details](LTVT%20function%20details).. [Main Screen](Main%20Screen)..  

* * *

## Table of Contents

* [Description](#description)
* [Details](#details)

## <a name="description"></a>Description

This section of the [Main Screen](Main%20Screen) display provides control over the way the image is rendered  

## <a name="details"></a>Details

![MoonDisplayPanel-annotated.JPG](files/MoonDisplayPanel-annotated.JPG "MoonDisplayPanel-annotated.JPG")  

1\. The _Min Size_ input box allows you to specify which features in the current [dot file](dot%20files) will be displayed when you click _Overlay Dots_. Setting the size to "-1" is a special code meaning to display only those features whose names are "flagged" in the dot file. Entering a value of "0" will display **all** the features in the dot file. Check the _Draw Circles_ box to draw circles around the dots using the diameters specified in the file. The _Mark Center_ box is unrelated to the dot file. It causes a reference mark to be placed at the center of the LTVT image each time the image is refreshed. Since when you click on the main image it is re-centered using the click-point as the new center, this can be very helpful for making small changes in positioning. _Display DEM in 3D_ works in conjunction with the _DEM_ button below it. If checked, the [digital simulation](Digital%20topography) of the Moon is generated with high and low features projecting above and below the average surface level. The resulting image is _not_ "3D" in the sense of [red-blue glasses](http://www.flickr.com/photos/ltvt/sets/72157600082995017/), but rather the equivalent of a distant [photo of a 3D object](Digital%20topography#3DTests). If unchecked, the computed pattern of light and shadow is displayed as if it were painted on a fixed radius sphere. That is faster, but less realistic, especially near the limb.  

2\. The _Label_ button is visible only if dots have been overlaid on the current view. If they have, clicking it will automatically label them with the names specified in the [dot file](dot%20file) from which they were drawn.  

3\. These three buttons are the main image drawing controls.  

*   _Dots_ creates a graphic without a background image, consistency only of the feature dots falling in the current area (and labels, if requested). This is very handy for preparing image overlays, such as for mouse-overs.
*   _Texture_ refreshes the current image area using the file specified below (in Section 5) for the texture.
*   _Overlay dots_ adds dots (subject to the _Min Size_ threshold) to the current image.
*   _DEM_ (available only in version 0.20 and above) generates a computer simulation of the Moon, treated as if it were a white plaster relief model, using the [Kaguya Digital Elevation Model](Digital%20Topography) data. It works only if an appropriate Kaguya [data file](Obtaining%20Kaguya%20DEM%20data) has been downloaded.

4\. _Reset_ returns the numeric values in the five white boxes to their default values and refreshes the image.  

5\. This set of radio buttons allows to select between a variety of source files for creating the image. The first three choices are always present, but you can change the files they point to with the [Change external file associations](Change%20external%20file%20associations) menu. The last two choices appear only if you [Load a calibrated photo](Load%20a%20calibrated%20photo) or [Load a map](Load%20a%20map). If the file identifier is in grey, it means the related image data has not yet been loaded into memory (a somewhat slow process that is performed only once when the image is first actually needed).  

6\. These controls affect the rendering of the image in the following ways:  

*   Images of the sort that can be displayed by LTVT are limited to 256 intensity levels for each color. _Gamma_, normally "1", is a number related to the way this limited number of levels is represented on the screen. Setting _Gamma_ to a value greater than 1 will emphasize detail in the shadows, and may make visible detail near the terminator that would not otherwise be visible.
*   _Zoom_ tells how many of the 641x641 pixel LTVT image boxes would be needed to cover the lunar diameter. Setting it to a value greater than 1 increases the magnification of the rendered image. There is no limit to how large a number you can use, but if it is too large you will see the individual pixels of the image as boxes.
*   _Rot._ rotates the image clockwise _about the Moon's projected center_ by the amount you specify (in degrees). The rotation is with respect to the default orientation specified in the [Cartographic options](Cartographic%20options), which is indicated at the top of the present box. In the example illustrated above, the vertical axis has been selected as the _local zenith_ (or vertical), rather than a reference direction on the Moon. This is the orientation seen with the naked eye, binoculars, or an altitude-azimuth mounted telescope. In the present case, with _Rot_ set to zero the orientation is as seen by the eye (or in such an optical system), except the display indicates the image has been reversed left and right (the combination of a local zenith axis and left-right inversion is typical of alt-az mounted compact reflectors with a star diagonal, such as a [Questar](http://www.questar-corp.com/questar.htm) without its optional tilting legs).
*   The _Grid_ input box can be used to draw lines of constant longitude and latitude. The spacing between them will be the number of degrees you specify. The default value of "0" means to draw no coordinate grid.

* * *

This page has been edited 6 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Jan 4, 2010 7:22 pm</div>
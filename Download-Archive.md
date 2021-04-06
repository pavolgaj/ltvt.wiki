[Downloads](Downloads).. [LTVT](LTVT%20Download)..  

* * *

## <a name="LTVT Download Archive-Description"></a>Description

This is an archive of earlier releases of LTVT. Go to the [LTVT Download page](LTVT%20Download) for the current version.  
<a name="More_revision_info"></a>  

## <a name="LTVT Download Archive-Revision History"></a>Revision History

Principal changes from v_0_21_2 to v_0_21_3 :  

1.  Compatible with current versions of [LOLA](Sources%20of%20Planetary%20DEM%20Data#LOLA) *.LBL files.
2.  Displays more detailed [information](DEM%20Options) on areas covered by polar DEM files.
3.  Uses less memory in reading integer format DEM data (including LOLA ).

Principal changes from v_0_21 to v_0_21_2 :  

1.  Can read additional [DEM formats](Sources%20of%20Planetary%20DEM%20Data).
2.  DEM file loading can be aborted and information about the currently loaded file is available at any time, not just at the initial load.
3.  Can correctly read [texture files](texture%20files) with "planetographic" latitudes.
4.  Minor corrections to information displayed when rendering [planets](Selecting%20Target%20Planet) other than Moon.

Principal changes from v_0_20_2 to v_0_21 :  

1.  Planets other than the Moon can be selected for computation of sub-observer and sub-solar points from the JPL ephemeris. This makes possible efficient display of textures of them, and calibration of photos for them, in much the same manner as for the Moon. The [Libration Tabulator](Libration%20Tabulator), [Moon Event Predictor](Moon%20Event%20Predictor) and [Photo Sessions Search](Photo%20Times%20Search%20Window) forms will also work with the alternate targets.
2.  In addition to the -180 to +180° east longitude system normally used for the Moon, the -360 to 0 or 0 to 360° systems used on other planets and some lunar maps can be selected for display of longitudes.
3.  Multiple *.ini files can be created for switching between options (including screen size, target planet, textures and image lists) suitable for different applications
4.  Additional feature dot information can be displayed from the right-click menu, including, in the case of IAU names, the name origin and, for lunar names, a web link to a related page on [the-Moon Wiki](http://the-moon.us).
5.  Comments can be stored with the image calibration data and displayed as notes when those images are retrieved.
6.  A wider variety of [DEM files](Sources%20of%20Planetary%20DEM%20Data) (including ones for planets other than the Moon) can be read. Details from the file header can be displayed when they are first opened.
7.  When a DEM has been loaded, height contours at user-selectable intervals can be added to any image.
8.  A new option has been added for exporting the current calibrated user photo to a planet-wide map in equirectangular projection.

Principal changes from v_0_20 to v_0_20_2 :  

1.  Improved [mouse readout](mouse%20readout) and [GoTo function](Go%20To%20Tool) when displaying [3D DEM simulations](Digital%20Topography).
2.  Two new [DEM Options](DEM%20Options) for generating computer simulations with different photometric functions.
3.  [Libration Tabulator](Libration%20Tabulator) permits listing events by amount of tilt, as an alternative to distance from disk center, and gives the [percent illumination](http://the-moon.us/wiki/Phase) in the listings.

Principal changes from v0_19_10_1 to v_0_20 :  

1.  The LTVT-generated image can be re-sized by dragging the outer edges of the main window. After resizing, redrawing the image with Zoom of 1 will set the full lunar diameter so that it just fits the height or width of the new image area, whichever is smaller (and no longer always 641 pixels).
2.  When a texture is drawn, there is a new [mouse option](Mouse%20Options) for displaying the location (row and column) and intensity (RGB and HSV values) of the point in the source photo that was used for coloring the current mouse point.
3.  The recently released [Kaguya DEM data](Obtaining%20Kaguya%20DEM%20Data) (if downloaded from JAXA) can be incorporated in several ways:
    1.  A new _DEM_ button next to the existing _Texture_ one will generate a [synthesized image](Digital%20Topography) of the lunar surface from the selected vantage point (sub-observer point) and lighting (sub-solar point). For example, clicking _Now_ and then _DEM_ will simulate the current appearance of the Moon from the currently-specified observing points. All the other normal LTVT options can be used, as with Texture maps, although the shadow-length interpretation tools will not be accurate (as mentioned below, height differences can be read directly from the DEM in the mouse-over display box).
    2.  The file that will be used is specified in a new [DEM Options](DEM%20Options) window. Any of the three DEMs in PDS .IMG format mentioned in [Obtaining Kaguya DEM Data](Obtaining%20Kaguya%20DEM%20Data) (low-res global, hi-res north polar and hi-res south polar) can be used. There are various options for the rendering including 2D or 3D (specified by a checkbox in the Main Window), and with or without cast shadows.
    3.  Once a DEM file has been loaded into memory (this happens when the first simulation is drawn), the default mouse readout (formerly "blank") gives, for all images and modes, the Kaguya elevation (if available) at the current mouse point.See [Digital Topography](Digital%20Topography) for examples of how the DEM-based simulations can be used to answer a number of previously-difficult questions.

Principal changes from v0_19_9 to v0_19_10 :  

1.  Correct problem with Abort button in Moon Event Predictor and error that could cause lists filtered by sun azimuth to omit valid events near 0/360.
2.  Add independent site selection drop-down boxes to each form requiring observer location input, and include a new button to append current site data to disk file.
3.  For Geocentric Observers, replace meaningless listing of Moon/Sun Alt/Az in Moon Event Predictor with printout of Moon's elongation (from Sun), percent illumination and "age".

Principal changes from v0_19_8 to v0_19_9 :  

1.  Improved ability to sort and search by [colongitude](http://the-moon.us/wiki/Colongitude) in the [Calibrated Photo Selection](Calibrated%20Photo%20Selection) form. It is now possible to find _all_ photos of any part of the Moon taken near a desired colongitude.

Principal changes from v0_19_7 to v0_19_8 :  

1.  The [Calibrated Photo Selection](Calibrated%20Photo%20Selection) form permits sorting and selecting photos by [colongitude](http://the-moon.us/wiki/Colongitude) as well as by [sun angle](http://the-moon.us/wikiSun%20Angle).
2.  The [Libration Tabulator](Libration%20Tabulator) has been improved.

Principal changes from v0_19_6 to v0_19_7 :  

1.  The [Tools Menu](Tools%20Menu) has a new option to add a circle to any lunar image representing the limb (limit of visibility) for the current time and observer.
2.  Interactive IAU and Rükl map zone numbers added to [mouse readout](mouse%20readout).
3.  Lunar librations as seen from current mouse point on Earth added to [Earth Viewer](Earth%20Viewer).

Principal changes from v0_19_5 to v0_19_6 :  

1.  The [Tools Menu](Tools%20Menu) has a new option to generate a [view of the Earth](Earth%20Viewer) as seen from the center of the Moon at any date and time. Using this option requires both that the user have the [Ephemeris Files](Ephemeris%20Files) needed to compute the geometry (which they probably have), and an [Earth Texture](Earth%20Texture) file (which they most like do not). A suitable Earth Texture is available in the file downloads below and is also included in the full (zipped) download package.
2.  Annotations on [saved images](Saving%20Images) have been improved to insure they always indicate the source of the up direction in the new Equatorial and Alt-Az display modes.

Principal changes from v0_19_4 to v0_19_5 :  

1.  Formerly, [dot files](dot%20files) were completely read from the disk each time information related to them was needed. They are now read into memory on the first need, and refreshed only if a change is detected in the underlying file. This increases somewhat the LTVT memory requirement, but greatly speeds up operations involving large dot files like UCLN2005.
2.  Status information has been added to the caption of the [Moon Display box](Main%20Screen) to make it clearer which [Cartographic Option](Cartographic%20Options) has been selected.
3.  A warning is issued if one attempts to make a [shadow measurement](Mouse%20Options) on a user-calibrated image when the current sub-solar point differs from the one in the photo's calibration data. The warning includes an invitation to replace the (possibly erroneous) sub-solar point with the one on file.

Principal changes from v0_19_3 to v0_19_4 :  

1.  Two new [Cartographic Options](Cartographic%20Options) permit Moon images computed for specific dates, times and observing locations to be oriented to correspond to the views expected in telescopes with equatorial and altitude-azimuth mounts ("naked eye" view).
2.  New [right-click](Right%20Click%20Image%20Menu) option permits automatic identification and labeling of all features that share the same parent name.

Principal changes from v0_19_2 to v0_19_3 :  

1.  When one is searching for photos showing a particular feature, the [Calibrated Photo Selection](Calibrated%20Photo%20Selection) menu now places a marker in each thumbnail indicating where that feature falls in the photo. The list can also now indicate (if requested) the libration state of each available photo.
2.  The [Dot Preferences](Dot%20Preferences) menu now includes a new option to place lettered crater designations on the side of the dot pointing towards the parent feature.
3.  It also includes an option to plot shadow measurements at a point relative to the other end of the shadow line that is corrected for the effects of perspective. In other words, both points are plotted on a sphere of the same radius, rather than at positions distorted by the difference in heights. This can be used, for example, to visualize whether a depth measurement being made inside a crater away from the Moon's center actually refers to a point near the center point of the crater or not.
4.  The [Circle Drawing Tool](Circle%20Drawing%20Tool) has a new button which can be used to initiate the recording of shadow measurements to a disk file. The recording includes the longitude and latitude of the point, the elevation difference and the distance of the measurement point from the position established in the Circle Drawing Tool. On the assumption that the reference points used for the shadow measurements are all at the same height, this creates files of height versus distance. When the reference point is a crater rim the file can be read, and results automatically plotted, by the companion [Crater Shadows Simulator](Crater%20Shadows%20Simulator). In other circumstances, any spreadsheet program, such as Excel, can be used to plot the height versus distance.
5.  The [Go To Tool](Go%20To%20Tool) includes a new panel for centering the display on Rükl map zones. The grid of 76 Rükl zones can also be automatically be superimposed on zero libration views using the [Tools Menu](Tools%20Menu).

*   For more details see the last part of the complete [LTVT_Revision_History.txt](files/LTVT_Revision_History.txt) and also the revised [Help File](Help%20Menu).

## <a name="LTVT Download Archive-Previous releases"></a>Previous releases

_(for current release go to [LTVT Download page](LTVT%20Download#LatestRelease))_  

Previous versions (no longer current):  

*   [LTVT_v0_21_3_1_full_version.zip](files/LTVT_v0_21_3_1_full_version.zip) -- _(6.42 MB; rev. 29 Apr 2010_
    *   _Note: "LTVT_v0_21_3_1.exe" replaces the original release "LTVT_v0_21_3.exe" which, as the result of a one character typo in the source code, failed to annotate saved 3D DEM simulations multiplied by a second texture with the identification of the second texture_
*   [LTVT_v0_21_2_full_version.zip](files/LTVT_v0_21_2_full_version.zip) -- _(6.42 MB; rev. 22 Mar 2010)_
*   [LTVT_v0_21_1_full_version.zip](files/LTVT_v0_21_1_full_version.zip) _(6.41 MB; rev. 6 Mar 2010)_
*   [LTVT_v0_21_full_version.zip](files/LTVT_v0_21_full_version.zip) _(6.41 MB; rev. 4 Mar 2010)_
*   [LTVT_v0_20_2_UpgradeFiles.zip](files/LTVT_v0_20_2_UpgradeFiles.zip) _(870 KB; rev. 21 Jan 2010)_
*   [LTVT_v0_20_1_UpgradeFiles.zip](files/LTVT_v0_20_1_UpgradeFiles.zip) _(870 KB; rev. 16 Jan 2010)_
*   [LTVT_v0_20_full_version.zip](files/LTVT_v0_20_full_version.zip) -- _(6.18 MB; rev. 28 Nov 2009)_
*   [LTVT_v0_19_10_1_full_version.zip](files/LTVT_v0_19_10_1_full_version.zip) -- _(6.16 MB; rev. 13 Jul 2009)_
*   [LTVT_v0_19_10_full_version.zip](files/LTVT_v0_19_10_full_version.zip) -- _(6310 KB; rev. 24 Mar 2009)_
*   [LTVT_v0_19_9_full_version.zip](files/LTVT_v0_19_9_full_version.zip) -- _(6301 KB; rev. 20 Mar 2009)_
*   [LTVT_v0_19_8_full_version.zip](files/LTVT_v0_19_8_full_version.zip) -- _(6300 KB; rev. 6 Mar 2009)_
*   [LTVT_v0_19_7_full_version.zip](files/LTVT_v0_19_7_full_version.zip) -- _(6298 KB; rev. 24 Jan 2009)_
*   [LTVT_v0_19_6_full_version.zip](files/LTVT_v0_19_6_full_version.zip) -- _(6292 KB; rev. 22 Nov 2008)_
*   [LTVT_v0_19_5_full_version.zip](files/LTVT_v0_19_5_full_version.zip) -- _(6064 KB; rev. 20 Nov 2008)_
*   [LTVT_v0_19_4_full_version.zip](files/LTVT_v0_19_4_full_version.zip) -- _(6064 KB; rev. 15 Nov 2008)_
*   [LTVT_v0_19_3_full_version.zip](files/LTVT_v0_19_3_full_version.zip) -- _(6057 KB; rev. 7 Nov 2008)_
*   [LTVT_v0_19_2_full_version.zip](files/LTVT_v0_19_2_full_version.zip) -- _(6041 KB; rev. 12 Jun 2008)_

## <a name="LTVT Download Archive-Source Code"></a>Source Code

_(for current source code go to [LTVT Download page](LTVT%20Download#LatestSourceCode))_  

[LTVT_Source_Code_v0_21_3_1.zip](files/LTVT_Source_Code_v0_21_3_1.zip) _(324 KB; rev. 29 Apr 2010)_

* Github branch: [APR_29_2010_v0_21_3_1](https://github.com/fermigas/ltvt/tree/APR_29_2010_v0_21_3_1)
***
[LTVT_Source_Code_v0_21_2.zip](files/LTVT_Source_Code_v0_21_2.zip) _(324 KB; rev. 21 Mar 2010)_

* Github branch: [MAR_21_201_v0_21_2](https://github.com/fermigas/ltvt/tree/MAR_21_201_v0_21_2)
***
[LTVT_Source_Code_v0_21_1.zip](files/LTVT_Source_Code_v0_21_1.zip) _(321 KB; rev. 6 Mar 2010)_

* Github branch: [MAR_06_2010_v0_21_1](https://github.com/fermigas/ltvt/tree/MAR_06_2010_v0_21_1)
***
[LTVT_Source_Code_v0_21.zip](files/LTVT_Source_Code_v0_21.zip) _(320 KB; rev. 4 Mar 2010)_

* Github branch: [MAR_4_2010_v0_21](https://github.com/fermigas/ltvt/tree/MAR_4_2010_v0_21)
***
[LTVT_Source_Code_v0_20_2.zip](files/LTVT_Source_Code_v0_20_2.zip) _(292 KB; rev. 21 Jan 2010)_

* Github branch: [JAN_22_2010_v0_20_2](https://github.com/fermigas/ltvt/tree/JAN_22_2010_v0_20_2)
***
[LTVT_Source_Code_v0_20_1.zip](files/LTVT_Source_Code_v0_20_1.zip) _(291 KB; rev. 16 Jan 2010)_

* Github branch: [JAN_16_2010_v0_20_1](https://github.com/fermigas/ltvt/tree/JAN_16_2010_v0_20_1)
***
[LTVT_Source_Code_v0_20.zip](files/LTVT_Source_Code_v0_20.zip) _(288 KB; rev. 28 Nov 2009)_

* Github branch: [NOV_28_2009_v0_20](https://github.com/fermigas/ltvt/tree/NOV_28_2009_v0_20)
***
[LTVT_Source_Code_v0_19_10_1.zip](files/LTVT_Source_Code_v0_19_10_1.zip) _(299 KB; rev. 25 Mar 2009)_

* Github branch: [MAR_25_2009_v0_19_10_1](https://github.com/fermigas/ltvt/tree/MAR_25_2009_v0_19_10_1)
***
[LTVT_Source_Code_v0_19_10.zip](files/LTVT_Source_Code_v0_19_10.zip) _(296 KB; rev. 24 Mar 2009)_

* Github branch: [MAR_24_2009_v0_19_10](https://github.com/fermigas/ltvt/tree/MAR_24_2009_v0_19_10)
***
[LTVT_Source_Code_v0_19_9.zip](files/LTVT_Source_Code_v0_19_9.zip) _(290 KB; rev. 20 Mar 2009)_

* Github branch: [MAR_20_2009_v0_19_9](https://github.com/fermigas/ltvt/tree/MAR_20_2009_v0_19_9)
***
[LTVT_Source_Code_v0_19_8.zip](files/LTVT_Source_Code_v0_19_8.zip) _(290 KB; rev. 6 Mar 2009)_

* Github branch: [MAR_06_2009_v0_19_8](https://github.com/fermigas/ltvt/tree/MAR_06_2009_v0_19_8)
***
[LTVT_Source_Code_v0_19_7.zip](files/LTVT_Source_Code_v0_19_7.zip) _(287 KB; rev. 28 Nov 2008-- replaces version released on 26 Nov)_

* Github branch: [NOV_28_2008_v0_19_7](https://github.com/fermigas/ltvt/tree/NOV_28_2008_v0_19_7)
***
[LTVT_Source_Code_v0_19_6.zip](files/LTVT_Source_Code_v0_19_6.zip) _(285 KB; rev. 22 Nov 2008)_

* Github branch: [NOV_28_2008_v0_19_6](https://github.com/fermigas/ltvt/tree/NOV_28_2008_v0_19_6)
***
[LTVT_Source_Code_v0_19_5.zip](files/LTVT_Source_Code_v0_19_5.zip) _(281 KB; rev. 20 Nov 2008)_

* Github branch: [NOV_20_2008_v0_19_5](https://github.com/fermigas/ltvt/tree/NOV_20_2008_v0_19_5)
***
[LTVT_Source_Code_v0_19_4.zip](files/LTVT_Source_Code_v0_19_4.zip) _(281 KB; rev. 15 Nov 2008)_

* Github branch: [NOV_15_2008_v0_19_4](https://github.com/fermigas/ltvt/tree/NOV_15_2008_v0_19_4)
***
[LTVT_Source_Code_v0_19_3.zip](files/LTVT_Source_Code_v0_19_3.zip) _(278 KB; rev. 7 Nov 2008)_

* Github branch: [NOV_07_2008_v0_19_3](https://github.com/fermigas/ltvt/tree/NOV_07_2008_v0_19_3)

* * *

This page has been edited 14 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Nov 8, 2010 2:07 pm</div>
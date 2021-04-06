
## Table of Contents

* [Description](#description)
* [Step-by-Step](#step-by-step)
* [More Advanced](#more-advanced)
* [Additional Information](#additional-information)

## <a name="description"></a>Description

These are instructions to enable those with no previous experience of LTVT to make [digital simulations](Digital%20Topography) of the Moon for comparison with what they see through a telescope eyepiece, or in timed and dated photos or drawings.  

## <a name="step-by-step"></a>Step-by-Step

1.  Download the full [zipped version](LTVT%20Download#FullDownload) of the basic LTVT software. Double-click on the compressed file icon (for the downloaded file) to reveal the unzipped folder within, and drag that to a convenient location on your hard drive. The uncompressed folder can, for example, be placed on the Desktop, or anywhere else you like. You may also wish to change its name to something simpler like "LTVT".
2.  Double-click the "LTVT_vnnn.exe" program file within that folder to start the program, and click the _**Now**_ button (in the upper left of the [Main Screen](Main%20Screen)) to display a shaded relief image of the Moon as it would currently appear to a geocentric observer (note that the "_High Resolution Shaded Relief_" and "_Clementine Photo Mosaic_" textures will not initially work since they are not included in the basic download package -- see [Texture Files](Texture%20Files) if you want them).
3.  Click _**Overlay Dots**_ and _**Label**_ (in the panel at right) to identify some prominent features. Try moving the mouse over the image and note the readouts in the [Mouse Position](Mouse%20Readout) panel in the lower right. Click on the image and note how it re-centers on the point you click. The magnification and rotation can be adjusted with the input boxes in the [Moon Display](Image%20controls) panel. _**Reset**_ goes back to a centered, unrotated, full disk image.
4.  The _**DEM**_ button will not initially work because [DEM files](Sources%20of%20Planetary%20DEM%20Data) are quite large, and none included in the basic package. For state-of-the-art simulations the [LOLA data sets](Sources%20of%20Planetary%20DEM%20Data#LOLA) from LRO are highly recommended.
5.  To use that data, go to MIT's [LOLA Cylindrical](http://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/) site and (and for 16 points per degree simulations) download the "[LDEM_16.IMG](http://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/LDEM_16.IMG)" (32 MB) and "[LDEM_16.LBL](http://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/LDEM_16.LBL)" (4 KB) files to your LTVT folder (established above). Alternatively, download "[LDEM_64.IMG](http://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/LDEM_64.IMG)" (506 MB) and "[LDEM_64.LBL](http://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/LDEM_64.LBL)" (4 KB) -- the resulting simulations will be significantly sharper, but also take longer to compute.
6.  Under the _[Tools](Tools%20Menu)_ at the top of the main screen select _[Change DEM options...](DEM%20Options)_ and click the button labeled _**DEM file**_. Use the dialog it generates to browse to and select the DEM file you want to use. Click _**OK**_ (twice) to return to the main screen.
7.  Click the _**DEM**_ button in the main screen and (after the computation is complete) the shaded relief image will be replaced with a DEM simulation for the stated date and time (and a geocentric observer).
8.  To show the image as it appears from your site, click the _[Location](Changing%20Observer%20Location)_ button at the top of the main screen. Select the "Use this location option" and enter the coordinates of your site. The image will recompute for that location using the current time.
9.  To orient the Moon as it appears in the eyepiece, go back to _[Tools](Tools%20Menu)_ at the top of the main screen and select _[Change cartographic options...](Cartographic%20Options)_. Under "Vertical Axis Orientation" select the kind of set-up you have ("Equatorial" for an equatorial mount, or "Local zenith" for an altitude/azimuth, "Dobsonian", or naked-eye observation). Also select "Invert Left-Right" and/or "Invert Up-Down" as appropriate to your situation (checking both will rotate the image 180°). Note that unless you are standing on the side of the telescope directly away from the Moon and looking exactly along its axis some additional rotation will be present, which can be compensated for with the manual "Rot" [input box](Image%20controls).
10.  Click "OK" to return to the [Main Screen](Main%20Screen), and then _**Reset**_ to verify the set-up.
11.  Click the _**DEM**_ button again and you should see a view approximating how the terminator looks in the eyepiece (for greater fidelity near the limb -- but at the cost of a longer computation time -- check the _**Display in 3D**_ box in the [Geometry panel](Geometry%20input-outputs).
12.  If everything is as you like it, go to [Files](Files%20Menu) in the upper left and ask to _**Save all options...**_ to the file called "LTVT.ini" in the program folder. If you exit LTVT and restart it, the selections you have made above should be automatically restored and you can create a DEM simulation for the current time simply by clicking _**Now**_ and then _**DEM**_.
13.  For simulating past or future observations, simply enter the date, time and observer location, then click _**Compute Geometry**_ followed by _**DEM**_.

## <a name="more-advanced"></a>More Advanced

*   Additional DEM files are available on the MIT site and elsewhere. For simulating details in the polar regions, which are more intensively sampled, and therefore more accurate than the rest of the Moon visit the [LOLA Polar](http://imbrium.mit.edu/DATA/LOLA_GDR/POLAR/IMG/) data archive. Data for selected areas around the poles are available with grid spacings down to 5 meters.
    *   Note that you have to download LOLA DEM files in pairs (*.IMG = data; *.LBL = explanatory text). If you have multiple DEM files on your hard drive, you can switch between them with the [DEM Options](DEM%20Options) dialog. Note also that (like [texture files](texture%20files)) the DEM files do not have to be in the LTVT program folder, or even all in the same folder, but you do have to tell the program where they are (and the *.IMG and *.LBL of each pair need share the same folder). You use the "_Save as default_" buttons if you want the current file assignments remain in effect the next time you start the program, or to be available with "_Restore defaults_".

## <a name="additional-information"></a>Additional Information

*   [Maurice Collins](http://moonscience.yolasite.com/) has posted an illustrated [set-up guide](http://moonscience.yolasite.com/resources/LTVT%20setup.pdf) (758 Kb) showing how he makes more realistic looking DEM simulations combining LOLA topography with the Clementine "albedo" map. Note, however, that the results can be misleading because the Clementine mosaic is not a true albedo map. It is increasingly "contaminated" by shadows as one moves towards the Moon's poles, and these will be present in the result even though the LOLA topography may not predict shadows those points. Nonetheless near the equator one can obtain quite realistic results resplendent with not only the LOLA topographic shadows and highlights but also crater rays and other albedo features detected by Clementine.

* * *

This page has been edited 7 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Dec 15, 2010 12:20 pm</div>
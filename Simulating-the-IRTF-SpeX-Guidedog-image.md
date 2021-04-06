## Table of Contents

* [Description](#Description)
* [Procedure](#Procedure)

## <a name="Description"></a>Description

The pages describing the [November](LCROSS-November-2008-Campaign) and [December](LCROSS%20Dec%202008%20Campaign) 2008 training exercises for the LCROSS impact present examples of LTVT-created images showing the expected appearance of the Moon as seen in the IRTF SpeXGuidedog slit-viewing imager (a 400x400 pixel equatorially-mounted array showing a 60x60 arc-second section of the sky). This page gives step-by-step directions for creating similar simulations for other date/time/locations.  

## <a name="Procedure"></a>Procedure

1.  [Download](LTVT%20Download) a copy of LTVT.
2.  Locate an Earth-based photo with lighting and librations similar to those expected. The expected conditions can easily be determined from the LTVT [Main Screen](Main-Screen): enter the date and location and ask it compute the geometry -- note the coordinates of the Sub-Observer and Sub-Solar points. The conditions at the time of any candidate photo can be similarly determined by the entering the date/time and location of the photo and again clicking "Compute". The conditions for a long list of photos taken at various dates and times from a given location can also be explored using the [Photo Times Search Window](Photo%20Times%20Search%20Window) (accessible from the Files... menu).
3.  Download the augmented 1994 ULCN dot file from the [December Campaign](LCROSS%20Dec%202008%20Campaign) page, and setting it as the current [dot file](dot%20files), [calibrate](User-Photo-Calibration-Window) the selected image to it, using any two (widely-spaced) reference points with known coordinates that are recognizable on the photo. For the photos mentioned on the December Campaign page, the calibration data is provided and can be simply cut and pasted into any LTVT cal data file (provided the corresponding images have been downloaded, and with possible hand editing of the disk locations where they are stored).
4.  From the LTVT Main Screen, go to the [Cartographic Options](Cartographic%20Options) and select the appropriate telescope configuration. For the IRTF SpeX Guidedog slit-viewing imager, choose "Equatorial" for the Vertical Axis Orientation. For a Dobsonian or other Alt-Az mounted telescope, "Local Zenith" might be the correct orientation. Also be sure to check the appropriate mirror-inversion options.
5.  Returning to the Main Screen, the date/time and observing location to the appropriate values for the conditions one wishes to simulate, then click "Compute". If you use the default USGS shaded relief map for the texture, you should see a crude simulated image of the Moon.
6.  Click on the region of the Moon you intend to observe to re-center the image on it.
7.  Adjust the [Zoom](Image-Controls) (and, if necessary, the **Rotation**) to match your imaging set-up. The LTVT Zoom tells how many of the square screen boxes it will take to span the lunar diameter. In the case of the IRTF SpeX Guidedog slit-viewing imager, the specification seems to be that it will cover 60 arc-seconds of sky. The appropriate zoom for this can be obtained by dividing the Moon's apparent diameter (in arc seconds) -- listed in the [Geometry input-outputs](Geometry%20input-outputs) box -- by 60\. For example, if the apparent lunar diameter from your observing site is 1879.1 arc-sec, an LTVT zoom of 1879.1"/60" = 31.32 will cause the LTVT simulation box to span exactly the same portion of the Moon as the SpeX Guidedog.
8.  Click the [Find Photos](Calibrated-Photo-Selection) button at the bottom of the Main Screen. Towards the top of the list of available photos you should see the sun angle at the current mouse point, and in the list of photos the sun angle (altitude and azimuth) at the same point in each of the available photos. You can also check the box to show the librations of each photo to assist in selecting one with librations similar to those in the main window.
9.  If your calibrated photo does not appear in the list (meaning LTVT does not think it includes the current mouse point), uncheck the **Sort** and **Filter** boxes and re-click the **List Photos** button. The last calibrated photo should appear at the end of the list.
10.  In the selection options at the bottom of the Photo Selector, choose "Load without altering main window parameters", then click **Select**
11.  The Main Screen will be repainted for the date/time/location you have chosen, but using the selected image to paint the background. If the lighting and libration are close, it should be a good match to what you will actually see.
12.  Click the mouse on the simulated image to re-center it on different fields (or use the [Go To Tool](Go%20To%20Tool) to make bigger steps). You may also wish to adjust the Zoom to getter a wider or narrower view.

* * *

This page has been edited 3 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Dec 4, 2008 4:30 pm</div>
[LTVT function details](LTVT%20function%20details).. [Main Screen](Main%20Screen).. [Tools Menu](Tools%20Menu)..  

* * *

## <a name="Earth Viewer-Description"></a>Description

A view of the Earth as viewed from the center of the Moon can accessed from the [Tools menu](Tools%20menu) at the top of the LTVT [Main Screen](Main%20Screen). Creating this view requires that the user have both any [Ephemeris Files](Ephemeris%20Files) needed to compute the geometry at the date and time of interest, and an [Earth Texture](Earth%20Texture) file with which to create the image.  

## <a name="Earth Viewer-Details"></a>Details

*   This function is accessed by clicking _Show Earth viewed from Moon_ in the [Tools menu](Tools%20menu). The image is created for the date and time currently specified in the input boxes at the top of the main screen. Like all other LTVT main screen menu functions it can be activated using a keyboard shortcut, in this case **ALT**-**T**-**E** (holding down the **ALT** key and then pressing **T** and then **E**).
*   The map indicates at a glance which half of the Earth the Moon will be visible from at that moment (observers near the center see it overhead; observers at the periphery see it near the horizon, either rising or setting), for which of those observers it will be seen in daylight, and for which in darkness.
*   In the following example, the map has been drawn using a date and time from an upcoming [solar eclipse](http://eclipse.gsfc.nasa.gov/SEpubs/20090722/rp.html) (2009 Jul 22 at 01:30 UT):

![EarthViewer_2009Jul22_Eclipse_annotated.JPG](files/EarthViewer_2009Jul22_Eclipse_annotated.JPG "EarthViewer_2009Jul22_Eclipse_annotated.JPG")  

*   1 : the first step is to set the date and time to the desired value
*   2 : the next step is finding _Show Earth viewed from Moon_ in the [Tools menu](Tools%20menu). Assuming the [texture file](Earth%20Texture) is available, the map will be drawn instantly (for this to happen seamlessly, the location of the file may need to be adjusted in the [File Associations Menu](File%20Associations%20Menu)).
*   3 : the reference mark at the center of the image represents the point on Earth that is directly under the Moon.
*   4 : moving the mouse gives a readout of the observing geometry at the current mouse point. In this case, the cursor (4) is hovering over a point in China where the Sun and Moon overlap in the sky.
*   5 : the readout shows that the [elongation](http://the-moon.us/wiki/Elongation) (the angular distance between the centers of the Sun and Moon) is zero. This is the point of maximum eclipse. The Moon also has an unusually large apparent diameter, insuring that the Sun will be completely covered. The Moon and Sun partially overlap at all positions where the mouse readout indicates the elongation is less than about 0.5°.

*   Here is a more typical example, showing the position of the Moon at the time the page was being written.

![EarthViewer_2008Nov22_CursorOnSublunarPoint.JPG](files/EarthViewer_2008Nov22_CursorOnSublunarPoint.JPG "EarthViewer_2008Nov22_CursorOnSublunarPoint.JPG")  

*   In this case the cursor is placed over the sub-lunar point. Note that the Moon is near the zenith, but (as indicated by the red and blue lines), this part of the Earth is in sunlight.
*   As in LTVT's lunar maps, the red and blue lines separate the sunlit and dark hemispheres of the Earth. Observers between the lines are seeing the Sun rise at the horizon. Those to the left of the blue line see the Moon in a predawn sky, but increasingly low as one moves towards the edge of the map.
*   Placing the cursor at any position will update the Mouse Position readout, revealing the exact relation of Sun and Moon from that position.

## <a name="Earth Viewer-Note"></a>Note

For those who would like to visualize where the Moon will be visible from without using LTVT, John Walker's [Earth-Moon Viewer](http://www.fourmilab.ch/cgi-bin/Earth/action?opt=-m) provides very similar functionality over the internet with many more decimal points of "precision" (but probably less accuracy). I had seen Walker's work in the past, but had completely forgotten about it by the time this feature was added to LTVT. Considering that, the result is remarkably similar. LTVT provides much additional geometric information in the mouseover. On the other hand, Walker's application is also geared towards showing near-current maps of cloud coverage on the Moon-facing side of the Earth, something that LTVT cannot do.  

* * *

This page has been edited 3 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Dec 6, 2008 10:17 am</div>
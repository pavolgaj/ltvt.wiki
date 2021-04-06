[LTVT function details](LTVT%20function%20details).. [Main Screen](Main%20Screen)..  

* * *

# <a name="Moon Event Predictor"></a>Moon Event Predictor

## Table of Contents

* [Moon Event Predictor](#Moon%20Event%20Predictor)
* [Description](#description)
* [Details](#details)
* [Additional Information](#additional-information)


## <a name="description"></a>Description

The **Moon Event Predictor** permits one to predict past or future times when a given lunar lighting situation can be observed from a particular location on Earth. It operates in either a [colongitude](http://the-moon.us/wiki/colongitude) mode (a kind of approximate indication of the general location of the terminator) or a [sun angle](http://the-moon.us/wiki/Sun_Angle) mode (a more precise indication of the lighting at a specific place on the Moon's surface.  

## <a name="details"></a>Details

The **Moon Event Predictor** is invoked by clicking the **Predict** button in the lower right corner of the [Main Screen](Main%20Screen). When you first click this button, all the relevant information (date, time, colongitude, observing location, selected screen center point on the Moon and the sun angle at that point) will be automatically copied to the **Moon Event Predictor** form. This makes it easy to predict recurrences of the lighting currently being illustrated; however, you are free to overwrite any of this information with manual entries at any time.  

![Moon_Event_Predictor_Window-annotated.JPG](files/Moon_Event_Predictor_Window-annotated.JPG "Moon_Event_Predictor_Window-annotated.JPG")  

**1**: The **Calculate** button refreshes the target **colongitude** and **sun angle**. You want to click this if you change the date/time or (in the sun angle mode) select a new point of interest.  

**2**: These boxes specify the target conditions you are looking for.  

*   **Colongitude** mode: the colongitude basically indicates the position of the terminator at the Moon's equator. The actual terminator can be twisted clockwise or counterclockwise depending on whether the Sun is south or north of the Moon's equator. The input boxes related to the Sun's latitude, and the tolerance on that value, are relevant only if you choose to **filter** the output in step **3**
*   **Sun Altitude Mode** : in this mode you specify the angle you want the Sun to have above (or below) the horizon as seen from a specific longitude and latitude on the Moon's surface. You can also optionally specify the desired azimuth (the clock angle of the Sun's rays as viewed from overhead and measured clockwise from north). The latter, and the allowable azimuth error, are relevant only if you choose to **filter** the output in step **3**. LTVT checks for possible recurrences of the sun angle by checking the lighting circumstances at fixed intervals specified by the **Search Step**. It explores a particular interval more carefully only if the values at the start and end of the step indicate that the sun angle passes through the requested value during that interval. Too coarse a **Search Step** can (especially for extreme sun angles near the Moon's poles) cause LTVT to miss an instance of the target lighting; but too small a step will slow the search process.

**3**: Clicking the **Tabulate** button produces a listing of events meeting the target criteria between the specified start and end date/times. If the **Filter Output** box is checked, the listing will show only those events (in the colongitude mode) where the Sun's latitude falls in a specified range, or (in the sun altitude mode) where the azimuth of the local lighting is in the specified range.  

**4**: **Observer Location** has no effect on the calculated lighting circumstances on the Moon; however it does affect where and how high the Moon and Sun will be located in the observer's sky at those times.  

**5**: The requested tabulation appears in this area. The columns are labeled, and their significance should be self-explanatory. In both modes they include the date and universal time of each matching event, the sun's latitude and colongitude, the librations and the positions of the Moon and Sun in the local sky. Events that cannot be observed because the Moon is below the horizon as seen from the specified observing location are listed, but in gray. In the **Colongitude** mode, the printout includes the longitudes of the Morning and Evening Terminators, which are, for most users, easier to visualize than colongitude. In the **Sun Altitude** mode it gives the actual altitude and azimuth of the Sun as seen from the target point on the Moon at the listed moment.  

**6**: The **Clear** button erases the current tabulation shown in the output area (item **5**). It has no other effect. The **Font** button lets you change the style of the printout, if you wish.  

## <a name="Moon Event Predictor-Additional Information"></a>Additional Information

In the example illustrated above the program has been asked to list instances in which the central crater Ptolemaeus could be seen from Jim's house with a low Sun from the east. As explained above, certain instances are grayed-out because they would not be visible from that location.  

The program can also operate in a geocentric mode, in which case the elevations and azimuths of the Moon and Sun relative to the observer's horizon are not meaningful. In that case, a listing of the Moon's elongation from the Sun, its theoretical percent illumination, and "age" (the fractional number of days since the preceding New Moon) are listed instead. Here is the corresponding output for a geocentric observer:  

![Moon_Event_Predictor_Window_geocentric.JPG](files/Moon_Event_Predictor_Window_geocentric.JPG "Moon_Event_Predictor_Window_geocentric.JPG")  

* * *

This page has been edited 6 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Mar 25, 2009 12:23 pm</div>
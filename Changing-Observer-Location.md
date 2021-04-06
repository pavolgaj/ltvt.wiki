[LTVT function details](LTVT%20function%20details).. [Main Screen](Main%20Screen)..  

* * *

# <a name="Changing Observer Location"></a>Changing Observer Location

## Table of Contents

* [Description](#description)
* [Details](#details)
* [Additional Information](additional-information)


## <a name="description"></a>Description

This form appears when you click the **Set Location** button in the [Main Screen](Main%20Screen). The observer location affects the computation of the Sub-observer point (the "librations), its percent illumination and the information about the Moon's position and size that appears in the Main Screen's upper right corner. This form lets you alter that selection.  

## <a name="details"></a>Details

![ChangeLocationWindow-annotated.JPG](files/ChangeLocationWindow-annotated.JPG "ChangeLocationWindow-annotated.JPG")  

*   1\. The location can be either "Geocentric" (an imaginary observer at the center of a transparent Earth), or a physical location on the Earth's surface ("Topocentric" locations).

*   2\. For topocentric locations, the information regarding longitude, latitude and site elevation (relative to mean sea level) can be entered manually or selected from a drop-down list (which reflects entries saved in a text file on disk). If values are entered manually, the program will check, after every key stroke, if there is a matching entry in the current list.

*   3\. The current longitude/latitude/elevation data can be **Saved** as the default. The default location will be used the next time LTVT is started, and can be restored at any time by clicking the **Restore Defaults** button. The default location does not have to correspond to an entry in the drop-down box.

*   4\. If the current longitude/latitude/elevation data does not correspond to a saved data set in the drop-down box, a special message will appear there. The **Add** button lets you assign a name to this data, and the new name will subsequently appear in the drop-down box. Do _not_ attempt to enter the new name in the drop-down box, as this will alter the data display before you click **Add**. Instead, simply click the **Add** button and the [New Site Name](New%20Site%20Name) input form will appear.

## <a name="additional-information"></a>Additional Information

*   For input information, the Falling Rain [World Gazetteer](http://www.fallingrain.com/world/index.html) is helpful if you know the name, but not the coordinates or elevation, of a site.
*   A list of amateur observing locations more complete than that provided with the basic LTVT download is available on the [Calibrated Full Disk Images](Calibrated%20Full%20Disk%20Images#ObservingLocations) page. It can be downloaded and substituted for the initial one, or edited at will:
    *   [Observatory_List_complete.txt](files/Observatory_List_complete.txt) -- _(19 kb; <span style="color: rgb(255, 0, 0);">rev. 18 Jul 2011</span>)_

*   The longitude/latitude/elevation data in the present form is automatically overwritten if you choose to [Load a Calibrated Photo](Calibrated%20Photo%20Selection) using the _"Overwrite Date/Time/Location"_ or _"Display at original scale and orientation"_ options. The new values will be those stored in the calibration data file.
*   Controls similar to those in the present form appear in the observer location areas of the [Moon Event Predictor](Moon%20Event%20Predictor), the [Libration Tabulator](Libration%20Tabulator) and the [Photo Times Search Window](Photo%20Times%20Search%20Window), except they do not have the **Save as Default**/**Restore Defaults** buttons. The locations used by the different forms are independent of one another: changing the location in one form does _not_ change the location in any of any of the other forms. A name added in any form is added to the disk file, and as a result will appear in all the other drop-down boxes the next time those forms are opened.

* * *

This page has been edited 7 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Jul 18, 2011 2:50 pm</div>
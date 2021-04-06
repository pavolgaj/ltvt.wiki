[LTVT function details](LTVT%20function%20details).. [Main Screen](Main%20Screen).. [Files Menu](Files%20Menu)..  

* * *

## <a name="Calibrated Photo Selection-Description"></a>Description

This menu permits one to select images for display in the LTVT main window. Images are selected from the current set of photo calibration data, which can include calibrated [Earth-based photos](User%20Photo%20Calibration%20Window) and photos [taken from space](Satellite%20Photo%20Calibration%20Window). It _does not_ lunar [charts and maps](LTO%20Chart%20Loader) for which the data has not been saved to disk.  

## <a name="Calibrated Photo Selection-Details"></a>Details

The following image is slightly out of date, but illustrates the functions of the buttons and readouts in the various areas.  
![PhotoSelector_Window-annotated.JPG](files/PhotoSelector_Window-annotated.JPG "PhotoSelector_Window-annotated.JPG")  

**1**: One selects here the calibration data file to be read.  
**2**: Displays the name and disk location of the currently selected photo.  
**3**: Clicking this button refreshes the lists. There are options to sort the list, and to filter it (which means to display only those photos which show a particular feature). More recent versions include options to display the librations in longitude and latitude, and to display, and optionally sort on, the solar colongitude (instead of filenames or solar altitudes).  
**4**: The list of available files is shown in the memo area. The numbers preceding the filenames are, in this case, the elevation and azimuth of the Sun as viewed from the point on the Moon's surface for which the list has been filtered. To display the detailed data for a particular photo, click on the line containing its name.  
**5**: The detailed data, including a thumbnail of the photo are displayed here. If the list is filtered, a blue plus mark on the thumbnail will indicate where the feature of interest is located. The calibration data shown in the white input boxes can be manually altered before loading the file (changes made here will _not_ change the disk record).  
**6**: There are several different ways that can be selected for refreshing the Main Window with the selected photo. These range from simply using it as a new "texture" with no other changes, to resetting the scale, date/time and observer location to exactly match the way the photo was originally taken. The default option (each time the program is started) is to overwrite only the sun angle (which is sufficient for making shadow measurements).  

As revised in LTVT v0_19_3: The display can now list the librations (the Sub-Observer Point location) for each photo, and if the list is filtered to show only photos containing a particular feature (specified by longitude and latitude), the current sun angle at the location (using the Sub-Solar Point in the Main Window) is indicated in a data line at the top of the list. The location of the feature in the selected photo is also given as a fractional distance from its left and top margins. Finally, the location of the feature is indicated by a reference mark superimposed over the thumbnail image.  

![PhotoSelector_Window_Full.JPG](files/PhotoSelector_Window_Full.JPG "PhotoSelector_Window_Full.JPG")  

In LTVT v0_19_8, a checkbox was added under the one for displaying librations. The new checkbox tells the program to display the Sun's [colongitude](http://the-moon.us/wiki/Colongitude) and latitude instead of sun angle and azimuth. When this is checked along with the Sort and Filter options, the available files (showing the feature of interest) will be listed in order of increasing colongitude.  

In LTVT v0_19_9, the memo area was widened, and the Colongitude check box relocated between the Sort and Filter boxes. Colongitude can now be listed and sorted upon independent of whether the list is "filtered" to display only those images containing a selected feature. This is useful, for example, for finding calibrated photos of small areas of the Moon taken at a colongitude similar to that of a [full disk image](Calibrated%20Full%20Disk%20Images).  

* * *

This page has been edited 9 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Mar 25, 2009 12:16 pm</div>
[Examples](Examples-of-Using-LTVT)...  

* * *

## Table of Contents

* [Description](#description)
* [Procedure](#procedure)
* [Results](#results)
* [Support Data](#support-data)

## <a name="description"></a>Description

This page demonstrates how LTVT and the database of links to [calibrated full disk images](calibrated%20full%20disk%20images) can be used to identify features in lunar images taken under less than ideal conditions.  

The case in point is a [full disk photo](http://notthepainter.com/2009/03/daytime-moon-jupiter-and-vega/) of the Moon taken by amateur Paul Cézanne (and his daughter) during daylight hours and mentioned on an [astronomy forum](http://www.cloudynights.com/ubbthreads/showflat.php/Cat/0/Number/3003672/page/0/view/collapsed/sb/5/o/all/fpart/1). According to the information on Paul's blog, it appears the photo was taken from [North Truro, MA](http://www.fallingrain.com/world/US/25/North_Truro.html), on March 21, 2009 at around 8:30 am EDT (= 12:30 UT).  

## <a name="procedure"></a>Procedure

A preliminary [calibration](User%20Photo%20Calibration%20Window) of [Paul's photo](http://notthepainter.com/wp-content/uploads/2009/03/moonprocessed-labeled800.jpg) was made by identifying Aristarchus at pixel (156,383) and the center of Gassendi at (271,572). Loading the photo using that data, the calibration was refined by selecting two more widely spaced points: Sharp at (175,262) and Zucchius at (411,698). This made it possible to overlay dots and names on the photo, but it was not immediately obvious which features would be expected to be brightest, darkest, and most prominent at this phase. That requires comparison with actual photos taken with similar lighting.  

Based on the date and time of Paul's photo, the Sun was at a colongitude of 212.4°, and a latitude of 1.3°. In the database, there are photos taken with the Sun at a similar latitude and at colongitudes of 210.9° ([ESO](http://www.eso.org/public/outreach/press-rel/pr-1999/pr-02-99.html)), 212.6° ([AstronoMinsk Imagers](http://objectstyle.org/astronominsk/Moon/Moon2008/Moon_20080530_en.htm)) and 216.4° ([Christian Viladrich](http://viladric.club.fr/astro/moon/phase/lunarphase.html)). There is also an image with the Sun at colongitude 213.6° ([AstronoMinsk Imagers](http://objectstyle.org/astronominsk/Moon/Moon2008/Moon_20080925_en.htm)), but the Sun, there, has a latitude of -1.1°, which causes the terminator to be significantly twisted relative to Paul's geometry.  

## <a name="Identifying Features on a Daytime Photo-Results"></a>Results

The following is a montage of LTVT screenshots showing the three photos mentioned above. The first shows the terminator slightly more to the right than Paul's photo, and last shows it a little farther to the left. The middle image is an almost exact match if the time is correct. The LTVT software has been used to re-map each of these to the geometry of Paul's observation, and the scale and orientation of each has been set to match that of the [original labeled photo](http://notthepainter.com/wp-content/uploads/2009/03/moonprocessed-labeled800.jpg).  

![PaulCezanne_DaylightPhotoMatches.JPG](files/PaulCezanne_DaylightPhotoMatches.JPG "PaulCezanne_DaylightPhotoMatches.JPG")  

The red and blue lines represent the theoretical position of terminator at the time of Paul's photo, and are the same and all three. As previously mentioned, the middle photo is the closest match to Paul's. The apparent darkness of the terminator in that photo compared to the other two is a bit deceptive and has to do, in part, with the way it was processed. Using LTVT (or any other photo-processing software) to increase the "[gamma](Image%20Controls)" will reveal additional detail in the shadows that is not present in the final photo.  

These synthesized screenshots can be compared to Paul's photo as displayed using the URL in his [blog](http://notthepainter.com/2009/03/daytime-moon-jupiter-and-vega/):  

![external image moonprocessed-labeled800.jpg](http://notthepainter.com/wp-content/uploads/2009/03/moonprocessed-labeled800.jpg "external image moonprocessed-labeled800.jpg")  

The identity of size and rotation allows that photo to be overlain on the LTVT screenshots, in which case the correspondence between features should be clear. But it is really better to use the LTVT software to directly plot and identify the features on the photo, and to "blink" between windows showing the various views.  

## <a name="support-data"></a>Support Data

For those who wish to explore this topic further, by using LTVT to interactively overlay dots, identify features, etc., the following files can be used in conjunction with the [Image Grabber](Image%20Grabber) to automatically download the images mentioned above and create a file of calibration data for them  

*   Cal data:
    *   [PaulCezanne_DaylightPhotoMatches_CalData.txt](files/PaulCezanne_DaylightPhotoMatches_CalData.txt) _(3 kb; rev. 26 Mar 2009)_
*   URL list:
    *   [PaulCezanne_DaylightPhotoMatches_URL_list.txt](files/PaulCezanne_DaylightPhotoMatches_URL_list.txt) _(2 kb; rev. 26 Mar 2009)_

Much of the data included in these files duplicates that already available in the database of [Calibrated Full Disk Images](Calibrated%20Full%20Disk%20Images). It has been extracted here for the benefit of those who want to download only this specific data set.  

* * *

This page has been edited 3 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Mar 28, 2009 5:06 pm</div>
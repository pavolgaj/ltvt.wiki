[Downloads](Downloads).. [LTVT downloads](LTVT%20Download)..  

* * *

## <a name="LTVT Special Version - Constant Illumination-Description"></a>Description

This page makes available a modified version of the LTVT executable file permitting [DEM simulations](Digital%20Topography) of planetary surfaces to be drawn with the Sun at a fixed azimuth and elevation.  

This one-off version of LTVT was prepared for New Zealand amateur Maurice Collins, and is the one used to produce the LPOD images from [April 22, 2010](https://www2.lpod.org/wiki/April_22,_2010) and [April 25, 2010](https://www2.lpod.org/wiki/April_25,_2010).  

## <a name="LTVT Special Version - Constant Illumination-Download"></a>Download

*   [LTVT_v0_21_3_1MC.exe](files/LTVT_v0_21_3_1MC.exe) -- program executable for Windows PC's _(1223 KB; <span style="color: #ff0000;">rev. 29 Apr 2010</span> )_
    *   _Note: "LTVT_v0_21_3_1MC.exe" replaces the original release "LTVT_v0_21_3MC.exe" which, as the result of a one character typo in the source code, failed to annotate saved 3D DEM simulations multiplied by a second texture with the identification of the second texture_

*   [ReadMe_LTVT_v0_21_3MC.txt](files/ReadMe_LTVT_v0_21_3MC.txt) -- explanation and notes _(5 KB; <span style="color: #ff0000;">rev. 25 Apr 2010</span>)_

*   [LTVT_Source_Code_v0_21_3_1MC.zip](files/LTVT_Source_Code_v0_21_3_1MC.zip) -- Delphi 6 source code: of interest only to those who wish to study the program's internal workings _(326 KB; <span style="color: #ff0000;">rev. 25 Apr 2010</span>)_

## <a name="LTVT Special Version - Constant Illumination-Instructions"></a>Instructions

As explained in the ReadMe file, this version is identical with the mainstream release version LTVT_v0_21_3.exe until a box near the Sub-solar Point input boxes in the [Main Screen](Basic%20Functions) is checked. Upon doing that, the boxes can be used to specify a fixed solar azimuth and elevation for rendering the DEM simulations.  

As with any other LTVT executable, it can be run simply by double-clicking on it, after downloading and copying to the folder containing a [complete download](LTVT%20Download). There is no need to remove or replace the existing version.  

Of course, in order to create DEM simulations it will also be necessary (if one has not yet done so) to download a [digital elevation model](Sources%20of%20Planetary%20DEM%20data) of the planetary surface. For the Moon, the Kaguya and LOLA 16 points per degree global models are suitable for many purposes. The LOLA 64 points per degree global model is even better.  

_Caution should be exercised in interpreting results from LTVT_v0_21_3MC.exe when this box is checked, since some of the output (which assumes the boxes represent the longitude and latitude of the sub-solar point) will likely be erroneous._  

## <a name="LTVT Special Version - Constant Illumination-Uses"></a>Uses

In addition to the uses suggested in the LPOD's, one use of LTVT_v0_21_3MC.exe is to quickly visualize the points on the Moon's surface that come into sunlight most in advance of, or after, the passage of the "normal" terminator (solar azimuth approximately +90° [east] or -90° [west]). These can be brought out by setting the solar elevation to progressively lower values, less than 0°. The features highlighted are those where the actual horizon as seen from that surface point is depressed relative to the nominal horizontal.  

As an example, on the Moon's farside, using LTVT_v0_21_3MC.exe one can quickly determine that under sunset conditions (solar azimuth = -90°) according to the LOLA global DEM, there is a point about 47 km northeast of [Lovell F](http://the-moon.us/wiki/Lovell) that remains in light with the Sun as much as -6.1° below the perpendicular to the local radial direction. According to that data, this point (near longitude 139.7°W and latitude 35.73°S) has an elevation of 1743.426 km from the Moon's center, which is 10-11 km higher than the floor of the large [Apollo basin](http://the-moon.us/wiki/Apollo), to its west, over which the sunlight streams.  

*   Additional examples of Maurice Collins' uses of the modified program can be found on his [Moon Maps](http://moonscience.yolasite.com/moon-maps.php) and his [LTVT-DEM](http://moonscience.yolasite.com/ltvt-dem.php) pages.

* * *

This page has been edited 5 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Apr 29, 2010 10:01 am</div>
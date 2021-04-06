[LTVT function details](LTVT%20function%20details).. [Main Screen](Main%20Screen).. [Tools menu](Tools%20menu)..  

* * *

## <a name="Changing the Target Planet-Description"></a>Description

Beginning with LTVT v0_21 it is possible to use the JPL [ephemeris files](ephemeris%20files) to compute the viewing geometry for solar system objects other than the Moon.  

## <a name="Changing the Target Planet-Details"></a>Details

The geometry needed to generate distant views of planetary bodies is completely determine by the longitude and latitude of the sub-observer point (which determines the viewing angle) and the sub-solar point (which dictates the lighting). When the **Now** or [Compute Geometry](Compute%20Geometry) buttons in the [Main Screen](Main%20Screen) are clicked, LTVT normally computes this data for the Earth's Moon. The **_Change target planet..._** option in the [Tools menu](Tools%20menu) brings up the following drop-down box:  

![PlanetSelection_form.gif](files/PlanetSelection_form.gif "PlanetSelection_form.gif")  

with a list of other planetary bodies that can be used as the basis for the computation.  

For example, if Mars is selected, the LTVT geometry display box (and all other LTVT screens and functions) will then refer to that planet rather than the Moon:  

![Mars_Geometry_Display.GIF](files/Mars_Geometry_Display.GIF "Mars_Geometry_Display.GIF")  

However, if _only_ the target planet is changed, the [dot file](Dot-Files#IAUPlanetaryNamedFeatures), the [texture files](texture%20files), the DEM (if one has been loaded) and the list of [calibrated photos](Calibrated%20Photo%20Selection) will continue to be the one's for the Moon, which not make much sense in the new planetary geometry.  

To make a switch to a comprehensive new set of textures, calibrated photos, and so on, see the directions for [Saving options](Saving%20options) and [Changing INI file](Changing%20INI%20file).  

* * *

This page has been edited 3 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Nov 8, 2010 2:56 pm</div>
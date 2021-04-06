[Examples](Examples-of-Using-LTVT)...  

* * *

## Table of Contents

* [Description](#description)
* [Background](#background)
* [April 14, 2010 Conjunction](#conjunction)
* [Avoiding Undersampling](#avoiding-undersampling)
* [Need to Correct Perspective?](#need-to-correct-perspective)
* [Making a composite simulation](#making-a-composite-simulation)
* [Interpreting the Crescent](#interpreting-the-crescent)
* [Identity of Patch "a"](#identity-of-patch-a)
* [Identity of Patches "b" and "c"](#identity-of-patches-b-and-c)
* [Other Features in Crescent](#other-features-in-crescent)
* [Conclusions](#conclusions)

## <a name="description"></a>Description

This page describes how LTVT can be used to identify the features observed in extremely thin lunar crescents.  

## <a name="background"></a>Background

Daytime photographic observations of the Moon near [conjunction](http://the-moon.us/wiki/conjunction) with the Sun seem to have been pioneered by [Martin Elsässer](http://the-moon.us/wiki/LPOD_Jan_31,_2008) in Germany, culminating in his [May 5, 2008](http://www.mondatlas.de/other/martinel/sicheln2008/mai/mosi20080505.html) photographs of the Moon a few minutes before and after conjunction, the exact moment of geocentric conjunction (the astronomical "New Moon") being blocked by clouds.  

Under these circumstances, a very thin crescent of light is seen at the limb, traveling over one of the poles, much as thin moving crescent of shadow is seen at [Full Moon](http://the-moon.us/wiki/Full%20Moon). The thickness of the crescent depends on the Moon's [elongation](http://the-moon.us/wiki/elongation) from the Sun (the apparent angular distance between their centers), a quantity which itself varies with the observer's position on Earth in a manner that can be displayed with the LTVT [Earth viewer](Earth%20viewer).  

Following upon Martin's work, a number of other observers have made similar observations of thin daytime crescents, most notably [Vincent Jacques](http://vjac.free.fr/skyshows/) who has photographed the Moon both [before](http://vjac.free.fr/skyshows/moon/waningcrescent.html) and [after](http://vjac.free.fr/skyshows/moon/waxingcrescent.html) conjunction, but usually by quite a few hours.  

Identifying the features seen in thin crescents has become increasingly easy with the release of better and better [digital models](Digital%20Topography#LodrigussCrescent) of the elevations of the lunar surface features, from which accurate simulations of the expected pattern of features can be generated.  

Extremely thin crescents are still somewhat challenging, but they, too, can yield their secrets.  

## <a name="conjunction"></a>April 14, 2010 Conjunction

The 12:29 UT geocentric conjunction of April 14, 2010 was particularly well observed from France, with Vincent photographing the crescent at [11:19 UT](http://vjac.free.fr/skyshows/moon/wanc/2010april14_wanc.html) and [Thierry Legault](http://www.astrophoto.fr/), an apparent newcomer to this exercise, clicking a photo at exactly [12:29 UT](http://astrosurf.com/legault/new_moon_2010april14.html) -- the latter picture being featured on the [Lunar Photo of the Day](https://www2.lpod.org/wiki/April_16,_2010) for April 16, 2010\.  

It should perhaps be noted that geocentric conjunction -- the official moment of astronomical New Moon -- is not usually the exact moment when the elongation from a particular location is at its smallest value (and hence when the observed crescent is thinnest and most difficult to see), and that the magnitude of the elongation near conjunction with the Sun varies widely from month to month. The minimum elongation of ~4.6° on April 14, 2010 was moderately large and is very similar to the elongations Martin photographed in May, 2008, but the pattern of light and shadow will be different because the difference in [librations](http://the-moon.us/wiki/librations) causes different features to be presented at the limb. The crescent of light passed over the Moon's south pole at this conjunction (indicating that the Moon passed north of the Sun, in the sky).  

Both Vincent and Thierry's photos appear to have been taken with equatorial mounts, with the camera aligned so that celestial north is at the top -- an orientation easily match with LTVT's [Cartographic Options](Cartographic%20Options), choosing "equatorial" with zero additional rotation. Both (especially Vincent) observed a particularly bright spot at about the 7 o'clock position.  

## <a name="April 14, 2010 New Moon-Avoiding Undersampling"></a>Avoiding Undersampling

In principal, identifying the features seen in a thin crescent with LTVT is simply a matter of creating a [3D simulation](Digital%20Topography#LodrigussCrescent) using an accurate digital elevation model, then moving the mouse over that image to identify the longitude and latitude of the features producing the areas of brightness that are seen. This procedure is easiest and most certain if the simulation is adjusted to be the same size as the photo being analyzed, allowing the corresponding features to be overlaid exactly.  

In the case of Thierry's photo, this corresponds to a [Zoom](Image%20controls) of about 1.2 with the standard LTVT 641x641 image area. The problem is that at that scale, the exact set of surface points that are evaluated for brightness and visibility are a very small, and not necessarily representative, subset of the surface as a hole. Hence, a particular pixel in the display can be bright or dark depending on the exact surface point that it corresponds to. The correspondence changes depending on how the simulation is positioned on the screen, and what zoom is used. The following is an example of a simple 641x641 pixel LTVT simulation with the lunar diameter set to match the scale of Thierry's photo:  

[![external image Legault_crescent_simulation_to_scale.jpg?size=64](files/external-d42f330ea167c5f39ed8d5126351e3c1.jpg?size=64 "external image Legault_crescent_simulation_to_scale.jpg?size=64")](files/Legault_crescent_simulation_to_scale.jpg) _<-- click for full-sized screen shot_  

The bright spot at 7 o'clock is evident, but its intensity, and the exact pattern of dots at other locations varies with zoom and positioning.  

What is needed is to increase the magnification until the surface is represented with greater fidelity, such that the significant bright areas are comprised of multiple contiguous pixels.  

One way to do this is to use a system with a larger display. A larger display area also helps. Here is an example of a small area around the bright spot obtained using the [LOLA](Sources%20of%20Planetary%20DEM%20Data#LOLA) 64 points per degree DEM and a system with a wide-screen LCD. It is equivalent to a normal zoom of slightly over 12:  

[![external image Legault_crescent_large_screen.JPG?size=64](files/external-8caf9b2f606c9eda36a91f52ef853eac.JPG?size=64 "external image Legault_crescent_large_screen.JPG?size=64")](files/Legault_crescent_large_screen.JPG) _<-- click for full-sized screen shot_  

There are now enough pixels evaluated that the broad patterns of light and shadow no longer vary with positioning on the screen.  

However reducing the zoom, even with a large display, returns to the undersampling problem:  

[![external image Legault_crescent_large_screen_low_zoom.JPG?size=64](files/external-576c07ae21df0c219bc89258366cccf2http://ltvt.wikispaces.com/file/thumbnail/Legault_crescent_large_screen_low_zoom.JPG?size=64 "external image Legault_crescent_large_screen_low_zoom.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Legault_crescent_large_screen_low_zoom.JPG) _<-- click for full-sized screen shot_  

## <a name="need-to-correct-perspective?"></a>Need to Correct Perspective?

There are also potential problems in that LTVT assumes a point-source Sun and creates orthographic (rather than true perspective) views. As a result of the Sun's finite size, a few of the rays reach the surface at angles up to about 0.25° higher than those used for the simulation. In localized areas, this can be corrected for by making a corresponding adjustment to the coordinates of the sub-solar point. As a result of the orthographic views (precisely parallel lines of sight to each surface point), the simulations show features slightly beyond what can actually be visible from the observer's finite distance on Earth: the actual lines of sight at the limb are lower than the ones used in the simulations by, again, up to about 0.25°. The importance of this can similarly be evaluated by artificially adjusting the coordinates of the sub-observer point.  

The following examples show simulations on the wide-screen display with the normal orthographic view based on the computed sub-observer point, and with that point corrected in a way corresponding to the additional 0.25° of the actual lines of sight to the limb.  

<table class="wiki_table">

<tbody>

<tr>

<td>Normal  
</td>

<td>Corrected  
</td>

</tr>

<tr>

<td>[![external image Legault_crescent_large_screen_computed_subobserver.JPG?size=64](files/external-26b2934ad1e86ee4fd13da83da0a3626http://ltvt.wikispaces.com/file/thumbnail/Legault_crescent_large_screen_computed_subobserver.JPG?size=64 "external image Legault_crescent_large_screen_computed_subobserver.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Legault_crescent_large_screen_computed_subobserver.JPG)  
</td>

<td>[![external image Legault_crescent_large_screen_corrected_subobserver.JPG?size=64](files/external-cd17599c121e567d965f155fd4f69410http://ltvt.wikispaces.com/file/thumbnail/Legault_crescent_large_screen_corrected_subobserver.JPG?size=64 "external image Legault_crescent_large_screen_corrected_subobserver.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Legault_crescent_large_screen_corrected_subobserver.JPG)  
</td>

</tr>

</tbody>

</table>

These "errors" in the LTVT simulations do not appear to have a major effect on the expected pattern of light and shadow.  

Note: LTVT versions 0_21_4 and beyond provide controls for exploring both the effects of the Sun's finite angular size and for automatically [correcting](Digital%20Topography#PerspectiveCorrection) for the varying viewing directions imposed by the Moon's finite distance from the observer.  

## <a name="making-a-composite-simulation"></a>Making a composite simulation

One way to at least partially overcome the undersampling problem is to stitch together a number of simulations with adequately high zoom to accurately render the surface features into a large, relatively high resolution mosaic, then use a photo processing software, like Photoshop, to reduce the mosaic down to the size of the image one wants to compare it with. In producing the reduction, the photo processing software will hopefully average over the relevant pixels, so that none of the lit areas will be missed.  

Here, for example, is a series of normal 641x641 pixel 3D simulations of pieces of Thierry's limb generated using the 16 pixels per degree LOLA DEM at a zoom of 4.8, stitched together then reduced in size by a factor of 4 with Photoshop using "bicubic" resampling. The result has an effective zoom of 1.2 and overlays nicely on Thierry's image.  

<table class="wiki_table">

<tbody>

<tr>

<td>Full size  
</td>

<td>Reduced  
</td>

</tr>

<tr>

<td>[![external image Legault_crescent_Zoom_4_8_simulation.jpg?size=64](files/external-7e2fba40503468f9305c946edf4a6be1http://ltvt.wikispaces.com/file/thumbnail/Legault_crescent_Zoom_4_8_simulation.jpg?size=64 "external image Legault_crescent_Zoom_4_8_simulation.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/Legault_crescent_Zoom_4_8_simulation.jpg)  
</td>

<td>[![external image Legault_crescent_Zoom_4_8_simulation_reduced.jpg?size=64](files/external-b88c4eff9263d9fbb45932c2fb1f66c7http://ltvt.wikispaces.com/file/thumbnail/Legault_crescent_Zoom_4_8_simulation_reduced.jpg?size=64 "external image Legault_crescent_Zoom_4_8_simulation_reduced.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/Legault_crescent_Zoom_4_8_simulation_reduced.jpg)  
</td>

</tr>

</tbody>

</table>

To make the mosaic easier to assemble, the normal annotations at the top and bottom of the saved LTVT images have been turned of in the [Dot/Label Options](Dot%20Preferences).  

## <a name="interpreting-the-crescent"></a>Interpreting the Crescent

In the reduced [mosaic simulation](files/Legault_crescent_Zoom_4_8_simulation_reduced.jpg) three particularly prominent patches of brightness in Thierry's image have been labeled "a", "b" and "c". In moving the mouse over the live 3D image, LTVT displays the longitude, latitude and elevation of the surface point accounting for the pixel being pointed to. [Right-clicking](Right%20Click%20Image%20Menu) and using the [Go to](Go%20To%20Tool) option allows on to create an aerial view of that area, which makes it much easier to identify the features.  

### <a name="identity-of-patch-a"></a>Identity of Patch "a"

A particularly useful technique for visualizing the surface areas giving rise to the areas of light seen in the crescent is to use LTVT to make aerial views showing first the surface areas lit by the Sun (the normal LTVT simulation), then use it to highlight the areas visible from Earth. The latter can be accomplished by creating a simulation with the sub-solar point manually set equal to the coordinates of the actual sub-observer point: a lit source with rays coming from that direction will illuminate exactly those areas of the surface that are visible to the eye.  

In the following, the image on the left is the normal simulation showing the areas lit by the Sun. The image next to it shows (as bright) the areas visible to the observable (the black portions of this image are blocked from view).  

<table class="wiki_table">

<tbody>

<tr>

<td>From Sun  
</td>

<td>From Observer  
</td>

<td>From Both  
</td>

</tr>

<tr>

<td>[![external image Legault_crescent_Idelson_area_lit_by__Sun.jpg?size=64](files/external-4f79af8d3fc4899a9ac99e10047283c7http://ltvt.wikispaces.com/file/thumbnail/Legault_crescent_Idelson_area_lit_by__Sun.jpg?size=64 "external image Legault_crescent_Idelson_area_lit_by__Sun.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/Legault_crescent_Idelson_area_lit_by__Sun.jpg)  
</td>

<td>[![external image Legault_crescent_Idelson_area_lit_by_observer.jpg?size=64](files/external-0d2536c04fee765ee52e6aa81151c2d0http://ltvt.wikispaces.com/file/thumbnail/Legault_crescent_Idelson_area_lit_by_observer.jpg?size=64 "external image Legault_crescent_Idelson_area_lit_by_observer.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/Legault_crescent_Idelson_area_lit_by_observer.jpg)  
</td>

<td>[![external image Legault_crescent_Idelson_area_overlay.jpg?size=64](files/external-90abe3bfecec200a7187e5065e4ef561http://ltvt.wikispaces.com/file/thumbnail/Legault_crescent_Idelson_area_overlay.jpg?size=64 "external image Legault_crescent_Idelson_area_overlay.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/Legault_crescent_Idelson_area_overlay.jpg)  
</td>

</tr>

</tbody>

</table>

Finally, using a photo processing software such as Photoshop, these two images can be "multiplied" together to produce an overlay in which everything is black except those areas that are _both_ in sunlight and visible from Earth. In the final image, this overlay has been colored red and superimposed on the first image. The names of some of the more prominent sunlit craters have also been added.  

Patch "a" (the bright feature at 7 o'clock in the April 14, 2010 images by Vincent Jacques and Thierry Legault) is seen to correspond to a relatively large and flat sunlit south polar plain near the crater **[Idel'son](http://the-moon.us/wiki/Idel%27son) L**, which by chance happened to be near the visible limb at this libration. This plain is mentioned in an earlier [LPOD](http://ww2.lpod.org/February_13,_2009), and is in the vicinity of the apparently imaginary "mountain" that Ewen Whitaker designated "[M6](http://the-moon.us/wiki/Whitaker%2C+1954)".  

By chance, Martin Elsässer's May 5, 2008 photos were taken with almost exactly the same southerly libration in latitude and the plain near Idel'son L features prominently in his photo taken 45 minutes after conjunction (at 13:03 UT), as well as in those taken after conjunction.  

_Note: for comparison with the April 14, 2010 observational photos, it would have been helpful to rotate all three of these simulations counter-clockwise by about 85° so that the terminator runs at about the same angle as in the original photos. The less bright red area between Idel'son and Idel'son L is also visible in the photos, but to the right of "a", due to the rotation._  

### <a name="identity-of-patches-a-and-c"></a>Identity of Patches "b" and "c"

The same technique is here applied to the two patches seen near the 6 o'clock position in Thierry's photo. These both turn out to arise from surface areas close to [Petrov](http://the-moon.us/wiki/Petrov). The lower resolution is because the 16 points per degree LOLA DEM was used here.  

<table class="wiki_table">

<tbody>

<tr>

<td>From Sun  
</td>

<td>From Observer  
</td>

<td>From Both  
</td>

</tr>

<tr>

<td>[![external image Legault_crescent_Petrov_area_lit_by_Sun.jpg?size=64](files/external-06fd37f852b7f4394d82586ff5d5968chttp://ltvt.wikispaces.com/file/thumbnail/Legault_crescent_Petrov_area_lit_by_Sun.jpg?size=64 "external image Legault_crescent_Petrov_area_lit_by_Sun.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/Legault_crescent_Petrov_area_lit_by_Sun.jpg)  
</td>

<td>[![external image Legault_crescent_Petrov_area_lit_by_observer.jpg?size=64](files/external-85c8b5c5e81adb15b48d4c6128da22e5http://ltvt.wikispaces.com/file/thumbnail/Legault_crescent_Petrov_area_lit_by_observer.jpg?size=64 "external image Legault_crescent_Petrov_area_lit_by_observer.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/Legault_crescent_Petrov_area_lit_by_observer.jpg)  
</td>

<td>[![external image Legault_crescent_Petrov_area_overlay.jpg?size=64](files/external-13d0bc9b60a8e40ce2065a957ecf26a8http://ltvt.wikispaces.com/file/thumbnail/Legault_crescent_Petrov_area_overlay.jpg?size=64 "external image Legault_crescent_Petrov_area_overlay.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/Legault_crescent_Petrov_area_overlay.jpg)  
</td>

</tr>

</tbody>

</table>

Patch "c" (the strong red area to the right of center) is centered on the floor of **[Jeans](http://the-moon.us/wiki/Jeans) N**, and arises because most of it is visible from Earth. Patch "b" in the simulation arises from the more diffuse and elongated zone of sunlit surface visible from Earth between [Petrov](http://the-moon.us/wiki/Petrov) and [Sikorsky](http://the-moon.us/wiki/Sikorsky).  

## <a name="other-features-in-crescent"></a>Other Features in Crescent

The simulations, particularly those with the 64 points per degree LOLA DEM reveal much detail which must be present but is too small, or too faint, to be seen in the Earth-based photos taken in the glare of the sunlit sky.  

Here, for example, is the [Mare Orientale](http://the-moon.us/wiki/Mare%20Orientale) region, which should (theoretically) be visible in the "vertical" portions of the limb in Vincent and Thierry's photos:  

[![external image Legault_crescent_MareOrientale_area.JPG?size=64](files/external-56158475880068615f0512d2c143ea47http://ltvt.wikispaces.com/file/thumbnail/Legault_crescent_MareOrientale_area.JPG?size=64 "external image Legault_crescent_MareOrientale_area.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Legault_crescent_MareOrientale_area.JPG) _<-- click for full-sized screen shot_  

Although far into the "horns" of the crescent, portions of the flat plains should be both in sunlight and visible from Earth as thin, highly foreshortened ribbons of light. An analysis similar to that of patches "a", "b" and "c", above, would reveal exactly which plains contribute, and why.  

## <a name="conclusions"></a>Conclusions

The above identifications suggest that the most prominent features in thin crescents are those areas where accidents of topography allow sunlit to spill onto relatively flat plains which, again by accidents of topography and libration, are not blocked from view and positioned just inside the observer's theoretical limb.  

* * *

This page has been edited 4 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Apr 27, 2010 12:16 pm</div>
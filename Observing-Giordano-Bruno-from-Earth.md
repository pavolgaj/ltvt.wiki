[Examples](Examples-of-Using-LTVT)...[Limb Regions](Limb%20Regions)...  

* * *

## Table of Contents

* [Nearside Rays](#nearside-rays)
* [The Crater](#the-crater)
* [Finding Optimum Times](#finding-optimum-times)
* [Simulating Appearance](#simulating-appearance)
* [Conclusion](#conclusion)

A posting on the Cloudy Nights [Lunar Forum](http://www.cloudynights.com/ubbthreads/showflat.php/Cat/0/Number/4582779) noted that farside crater [Giordano Bruno](http://the-moon.us/wiki/Giordano%20Bruno) is on the [NexStar Lunar List](http://www.nexstarsite.com/NexStar50/nexstar50lunarlist.htm) of objects for Earth-based amateur's to seek, and asked for guidance as to what one should look for.  

## <a name="nearside-rays"></a>Nearside Rays

As noted in the responses, rays from this recent farside impact are theoretically visible on the hemisphere visible from Earth. Indeed in the pre-spacecraft imaging days, some amateurs tried to deduce the location of farside craters by projecting back over the limb the paths of rays visible from Earth, and [Wilkins and Moore](http://the-moon.us/wiki/Wilkins%20and%20Moore) published a chart predicting about 8 farside craters in the prefatory material to their well-known book. Their prediction of a farside [ray crater](http://the-moon.us/wiki/Ray%20Craters) at roughly the position of Giordano Bruno seems to be one of their successes, although a large element of luck may have been involved.  

The March 21, 2007 [LPOD](https://www2.lpod.org/wiki/March_21,_2007) gives a modern overhead view of Giordano Bruno. Some rays lie a little beyond [Mare Crisium](http://the-moon.us/wiki/Mare%20Crisium), one likely segment running roughly from near the south side of [Plutarch](http://the-moon.us/wiki/Plutarch) to [Alhazen](http://the-moon.us/wiki/Alhazen). Like all rays, they should be brightest from Earth under near [Full Moon](http://the-moon.us/wiki/Full%20Moon) lighting. One should be able to locate them by their position relative to those recognizable (if little known) craters, or by reading their coordinates off something like the Clementine overhead view, then marking those same coordinate positions on other photos/images. Rectifying an Earth-based image, and comparing it to the high-Sun space-based view of the rays provided by the Clementine texture should also be helpful.  

Although these rays should be visible at almost any Full Moon, they do not appear to be nearly as conspicuous on Earth-based photos as they are on the overhead views taken from space.  

## <a name="the-crater"></a>The Crater

Although its [Tycho](http://the-moon.us/wiki/Tycho)-like rays make Giordano Bruno a very prominent farside object, the crater itself at longitude 102.74°E and latitude 35.92°N is "normally" 100.3° from the center of the disk we see from Earth, and is brought to the limb (approximately 90° from disk center) only under the most extreme conditions of [libration](http://the-moon.us/wiki/librations) recurring only roughly once every 18 years. Even then, at a mere 22 km in diameter (much smaller than 86 km Tycho) it should be expected to be extremely difficult to recognize in profile.  

LTVT contains within it not only tools for simulating what Giordano Bruno will look like at maximum libration, but also a an efficient tool (the "[Libration Tabulator](Libration%20Tabulator)") for determining and listing the most favorable times for observing any limb object.  

### <a name="Observing Giordano Bruno from Earth-The Crater-Finding Optimum Times"></a>Finding Optimum Times

The following steps suggest a generic approach problems regarding the visibility of objects at the limb (with the program running, and assuming the help file has been properly installed, at any point context sensitive on-screen help by pressing F1 on the keyboard):  

1.  In the menu bar at the top of the [main screen](main%20screen), click "Tools... [Go to](Go%20To%20Tool) named feature..." and start typing "Giordano Bruno" in the input box.
2.  When you see its name in the drop-down box, click on it, and then click the [Aerial View](Go%20To%20Tool) button. You should now see a overhead view of the Moon centered on it (the files used to "paint" the view will depend on your selections).
3.  Again in the menu bar at the top of screen, click "Tools... [Tabulate librations](Libration%20Tabulator)...". You should see the longitude and latitude of Giordano Bruno already entered in the "Target Parameters" input boxes. If not, enter 102.74°E and 35.92°N for the target coordinates.
4.  In the "Constraints" section of the [Libration Tabulator](Libration%20Tabulator), for the "Max. Center Distance" enter some desired value like 90° (feature on limb or closer) and for observer location, check the "Geocentric Observer" box. Set the start and end dates to some desired range of interest, such as 1/1/2000 to 1/1/2025 (ideally covering at least a full 18-year lunar cycle) and the search step to a fairly coarse sampling interval, say 60 minutes. Check the "List start/end" box and finally click the Tabulate button and wait for the results to appear. They should look like this: [listing with 90° limit](files/GiordanoBruno_LibrationTabulator_output_90deg_limit.txt)
5.  If you see a "No events found" message, try using a more tolerant "Max. Center Distance" (say 91° instead of 90° : [listing with 91° limit](files/GiordanoBruno_LibrationTabulator_output_91deg_limit.txt)). However, for Giordano Bruno, with the preceding settings I find two occasions when the crater's center was, or will be, less than 90° from disk center for a geocentric observer: for 22 hours on November 29, 2003 (reaching 89.93°) and again 18 years later for 15 hours on December 10, 2021 (reaching 89.97°).
6.  You can hone in on either of these events (or the wider range of opportunities obtained with a more tolerant "Max. Center Distance"), by changing the "Observer Location" to your expected location, a small range of dates around those where you have found a geocentric event, and selecting a finer sampling interval, such as 5 minutes. Observers north of the Earth's equator and Giordano Bruno is north of the Moon's equator, will find they actually see it a bit more onto the disk than a geocentric observer, however they will also be constrained by the Moon having to be above your horizon (and ideally the Sun below your horizon) -- you can specify by how much -- at the favorable time. So they will find slightly better events, but fewer of them.

Using the above steps, for an observer in the Hudson River Valley area of New York (longitude -74°W, latitude 42°N), LTVT predicts the best opportunity in the last 18 year cycle would have been just after sunset on November 29, 2003 (21:25 UT), when the center of Giordano Bruno was 89.5° from disk center (it would have been very slightly more onto the disk if one was able to observe in the afternoon, before sunset): [listing with 90° limit for Hudson River Valley](files/GiordanoBruno_LibrationTabulator_output_90deg_limit_HudsonValley.txt)  

### <a name="Observing Giordano Bruno from Earth-The Crater-Simulating Appearance"></a>Simulating Appearance

*   _Note: in the following click on the thumbnail images to see full-sized screenshots_

Next, having found a date and time when the center of the crater in question is as far onto the disk as possible, you can return to the LTVT [Main Screen](Main%20Screen) and enter that information in the date/time input boxes and click "Compute Geometry" to visualize what the Moon will look like from your location at that date and time. Going back to "Tools... [Go to](Go%20to%20tool) named feature..." and entering Giordano Bruno and this time clicking the "Center On" button will center the computed image on your feature without changing the geometry. You can then zoom in on its location by setting a value in the Zoom box of the [Moon Display](Image%20Controls) tools and clicking any of the buttons such as "Dots" or "Texture" (assuming you have followed the steps necessary to add texture files to your installation).  

Here, for example, is a standard 2D LTVT rendering of the limb region containing Giordano Bruno as seen from the Hudson Valley area of New York just after sunset on November 29, 2003 (21:25 UT), with the center of Giordano Bruno 89.5° from disk center, painted using the Clementine [texture](texture%20files):  

*   [![external image Giordano_Bruno-LTVT_Clementine.jpg?size=64](files/external-e279b0a6dde465e93534c852419652e1.jpg?size=64 "external image Giordano_Bruno-LTVT_Clementine.jpg?size=64")](files/Giordano_Bruno-LTVT_Clementine.jpg)

Unfortunately, because of the overlapping of topography (and consequent hiding of distant features by ones closer to us) it's not really possible to get a good idea of how the limb will appear without employing the 3D [digital elevation models](digital%20topography) ("DEM's") available from such sources as the LOLA experiment onboard LRO, and even then what you see is generally a superposition of ridges beyond ridges and may not be immediately obvious which named features these are related to.  

The image comes somewhat more to life when one asks LTVT to use the [LOLA DEM](Sources20%of%20Planetary%20DEM%20Data#Sources%20of%20Planetary%20DEM%20Data-LRO/LOLA%20Moon%20DEMs) to simulate the 3D view although the identity of the features seen at the extreme limb is still less than obvious:  

*   [![external image Giordano_Bruno-LTVT_limb_simulation-labeled.jpg?size=64](files/external-700b9d6381217550ef084665c790bb9d.jpg?size=64 "external image Giordano_Bruno-LTVT_limb_simulation-labeled.jpg?size=64")](files/Giordano_Bruno-LTVT_limb_simulation-labeled.jpg)

One technique for identifying the source of these features is to move the mouse in from the sky area to where it first touches the limb, at which point the [mouse readout](Mouse%20Readout) indicates the lunar longitude, latitude and elevation of that point (the longitude/latitude of several limb points have been labeled on the image). Holding the mouse on any one of these, for example the outer edge of the little bump just beyond the expected position of Giordano Bruno, where the readout is 101.912°E/36.084°N, and then carefully invoking the [Go To tool](Go%20To%20tool) with a right-click of the mouse, and finally asking for an Aerial View, one can obtain an overhead view centered on the true origin of the pixel:  

*   [![external image Giordano_Bruno-LTVT_aerial_LOLA_grayscale.jpg?size=64](files/external-5f2fc2954ec19d604452572442441e16.jpg?size=64 "external image Giordano_Bruno-LTVT_aerial_LOLA_grayscale.jpg?size=64")](files/Giordano_Bruno-LTVT_aerial_LOLA_grayscale.jpg)

indicated here by the light blue plus mark at the center of the overhead image (the light blue line having been added with the [Limb Drawing Tool](Limb%20Drawing%20Tool)) painted using a [grayscale texture](Additional%20Textures#Additional%20Textures-LOLA%20Global%20Topography) representing the LOLA DEM (light = high; dark = low). It is apparent, then, that this bit of the limb is not Giordano Bruno, but rather the ridge shared with [Harkhebi](http://the-moon.us/wiki/Harkhebi) on its Earth-ward side, which is hiding the interior of the crater from view.  

The following screenshot uses LTVT to provide a more efficient, if somewhat unconventional, way of understanding which features one expects to be able to see at the limb, and which features will be hidden:  

*   [![external image Giordano_Bruno-LTVT_limb_visibility.jpg?size=64](files/external-99620a4313e8a5554ee6fb138ee7cefd.jpg?size=64 "external image Giordano_Bruno-LTVT_limb_visibility.jpg?size=64")](files/Giordano_Bruno-LTVT_limb_visibility.jpg)

It was obtained by asking LTVT to generate an overhead view of the Giordano Bruno region if the Moon were illuminated by a light source from the direction you will be observing from on Earth. This was accomplished by artificially setting the lunar coordinates what is called the "[sub-solar point](http://the-moon.us/wiki/subsolar%20point)" (the direction from which sunlight originates) to the computed coordinates of the "[sub-observer point](http://the-moon.us/wiki/Sub-Earth%20Point)" (the direction from which an observer in the Hudson Valley would be looking, in this case 7.790° lunar longitude and 7.597° latitude -- the light blue vertical line being the nominal [geometric limb](Limb%20Drawing%20Tool) that would be expected from that direction if the Moon were a featureless sphere). Since we view the Moon along the same straight lines of sight as the light emanating from this source, the areas that are illuminated in this simulation are all visible to us (albeit as seen stacked on after another at an extreme grazing angle from the left), while those painted black are hidden from view. The last "illuminated" features on the left are the final ones we see at the extreme limb.  

As the overhead simulation indicates, we expect to see at the limb the inner wall of the far rim of the 41 km diameter crater Harkhebi J, and also the inner wall of the far rim of 26 km Harkhebi K, however Giordano Bruno is black, indicating our visual rays are blocked by the ridge from J to K (which seems to be a segment of the rim of 273 km [Harkhebi](http://the-moon.us/wiki/Harkhebi), but might also be thought of as a bit of the outer rim of 22 km Giordano Bruno).  

By either of these methods one can then label the 3D simulation to indicate the origin of the features seen at the extreme limb:  

*   [![external image Giordano_Bruno-LTVT_limb_simulation.jpg?size=64](files/external-de27fd1427665981ab847ea427307457.jpg?size=64 "external image Giordano_Bruno-LTVT_limb_simulation.jpg?size=64")](files/Giordano_Bruno-LTVT_limb_simulation.jpg)

## <a name="conclusion"></a>Conclusion

It is evident from the labeled 3D simulation that even with the most extreme libration available from Earth every 18 years or so, one can at most locate with some difficulty the point where Giordano Bruno itself is hidden by the ridge on its Earthward side, separating it from Harkhebi.  

In principle, some of Giordano Bruno's impact rays spill over onto the lunar hemisphere visible from Earth, but they do not seem to be particularly prominent.  

A farside crater such as [Compton](http://the-moon.us/wiki/Compton), a bit farther to the north, would seem a much more interesting challenge for Earth-bound observers. It is 3° closer to the Moon's mean center, and MUCH larger (164 km vs. 22 km).</div>
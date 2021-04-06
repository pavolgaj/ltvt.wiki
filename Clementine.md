[Downloads](Downloads).. [Satellite images](Satellite%20image%20downloads).. [Image Resources](Image%20Resources)..  

* * *

## <a name="Clementine-Description"></a>Description

The [Clementine](http://nssdc.gsfc.nasa.gov/planetary/lunar/clementine1.html) mission orbited the Moon for about two months in 1994, returning thousands of moderately high-resolution images of small areas of the Moon's surface from an altitude of about 400 km.  

## <a name="Clementine-Details"></a>Details

*   Selected Clementine images in a variety of wavelengths were assembled into a set of well-known global lunar mosaics that have been used as texture files for the [Virtual Moon Atlas](http://the-moon.us/wiki/Virtual%20Moon%20Atlas), [Map-a-Planet](http://the-moon.us/wiki/Map-a-Planet) and many others. But there are many Clementine images that are not part of the mosaics.
*   Individual images collected by Clementine are labeled by an somewhat abstruse system of [frame numbers](Clementine%20Frame%20Numbers) that identify the sensor, filter, and additional information. All photos in the lunar series begin with the prefix letter "L".
*   One of the most easily web-accessible pathways to the archive of Clementine photography is via NASA's Planetary Data Service [Imaging Node](http://pdsimg.jpl.nasa.gov/Missions/index.html).
    *   The easiest to use interface at the PDS Imaging Node is the [Product Search](http://pds-imaging.jpl.nasa.gov/cgi-bin/Clem/jpl_clsearch.pl), where individual frames can be retrieved by frame number (under "TIME") or a variety of other criteria. If successful, the image is retrieved in a *.GIF format displayed in the web browser window, along with the support data in an easily understood format (but also downloadable as a *.LBL text file)
    *   The [Online Data Volumes](http://pds-imaging.jpl.nasa.gov/Admin/resources/cd_clementine.html) service provides access to the frames in a tree-like format, sorted by orbit and sensor. However the support data and compressed image that can be retrieved in this way are combined in a single file that requires special software to decode and display.
*   The Clementine frames used for assembling the global 750 nm mosaic form the basis of the USGS's recent [Unified Lunar Control Network 2005](http://pubs.usgs.gov/of/2006/1367/) (ULCN2005), a set of points with supposedly known longitudes and latitudes on the Moon and x-y pixel positions on particular Clementine frames.
*   The [Clementine-ULCN2005 Point Lister](Clementine-ULCN2005%20Point%20Lister) (provided here under [Utility programs](Utility%20programs)) is intended to automate the process of calibrating the frames used in the ULCN2005 by taking advantage of the GIF images and LBL data available via the PDS Imaging Node's Clementine Product Search.
*   The USGS has developed "warped" versions of the [750 nm basemap](http://webgis.wr.usgs.gov/pigwad/down/moon_warp_clementine_750nm_basemap.htm) and several other products that attempt to remove the distortions in the original mosaics by forcing the features to the positions expected in ULCN2005\. The Moon is represented by a series of tiles in simple cylindrical projection. These tiles (if converted to an LTVT-readable JPG or BMP format) can be loaded into LTVT as alternate textures. The Warped Clementine and Warped Lunar Orbiter maps should give accurate coordinate readouts for the features depicted, and can be used to register images of unfamiliar regions.

* * *

This page has been edited 2 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Sep 27, 2008 5:17 pm</div>
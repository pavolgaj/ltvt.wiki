## <a name="Sources of Planetary DEM Data-Description"></a>Description

This page lists some sources of [Digital Elevation Models](Digital%20topography) (DEM's) that have been successfully rendered with LTVT v0_21_1 (LRO LOLA data may require version [v0_21_2](LTVT%20Download), or higher).  

## <a name="Sources of Planetary DEM Data-About DEM files"></a>About DEM files

DEMs with a *.IMG extension are in NASA Planetary Data Systems (PDS) format. LTVT can read these if they are a DEM, but there are many *.IMG files that are *not* DEM's. A *.IMG binary data file that does not contain the information necessary to interpret it as gridded height data obviously won't display correctly in LTVT, and it will generally complain about the header information it is unable to find. This information is highlighted in the header by certain keywords, that are supposed to be standardized. However, due to a lack of uniformity in the way providers prepare DEMs, and a variety of optional PDS keywords with similar meanings, LTVT may reject a valid DEM file because it doesn't recognize a keyword chosen by the provider. In that case, the name of the item LTVT says it can't find or interpret should be noted so that instructions for recognizing them in the future can be added to the program code.  

PDS (*.IMG) files often have the image details embedded as an ASCII header at the start of the binary data, but in some cases that information is supplied in a separate file with the same name but a *.LBL extension. Sometimes *.LBL files are supplied even though the information is already present in the *.IMG file. In that case, LTVT ignores the *.LBL file. *.LBL files, if needed, should be kept in the same directory with the corresponding *.IMG files.  

*.CUB files are in the USGS "ISIS" format, which was formerly very similar to the PDS format, but now somewhat different. LTVT attempts to read the two styles. Again, the information needed for decoding the DEM can be embedded in ("attached to") the data file, or supplied as a separate label. I am not sure of the extension used for ISIS detached labels.  

*.BIL is a simple old easy to read and write format that seems to have fallen from favor.  

Notes:  

*   1\. When changing the DEM file under LTVT "Tools..Change DEM options..." you need to use the "Files of type" drop-down box in the file opening dialog to make the files with extensions other than *.IMG visible.

*   2\. If you want a record of how long it takes to load and process the DEM file from disk, under "Tools..Change DEM options..." check the box that says "Display computation times" _before_ loading the file. You will then see that information, and more, when you click the "DEM info" button. After that, you can uncheck "Display computation times" if you don't want to be told how long it takes to produce each subsequent simulation.

*   3\. Note that a DEM may initially display as a black square if it is situated in a part of the planet that is in darkness. To see detail in the DEM you need to use the LTVT sub-solar point input boxes to select a Sun position that will throw light on the area to be rendered.

*   4\. In working with very large DEM's, to speed up the computations, under "Tools..Change DEM options..." you may wish to initially turn off the "Compute cast shadows" option. This will still show the surface slopes based on the local tilts relative to the light source. Computing the shadows adds realism, but since LTVT does not know where a shadow casting object may be located it has to step through the DEM grid checking the heights a square at a time (in the direction towards the Sun). For a large DEM this can involve a large number of steps.

*   When you want to add shadows, you can start with the "Grid step multiplier" set to a value considerably greater than one. For example a multiplier of "10" will check only every 10th grid square. This may occasionally miss a shadow casting peak, but it will be quicker by a factor of 10.

*   The same applies to the 3D computations which require stepping through the grid looking for a point that may hide a surface point from visibility from Earth. Again, a large Grid Step Multiplier may miss a small obstruction, but you will get an approximate result a lot faster.

*   5\. The file sizes in "kb" listed below are for identification purposes only. These are the "Size" listed in the Windows file directory listing, and may or may not be the precise data file size in units of 1024 bytes/kb.

* * *

## <a name="Sources of Planetary DEM Data-SELENE/Kaguya laser altimeter DEMs"></a>SELENE/Kaguya laser altimeter DEMs

The rather intricate steps required to obtain the Kaguya/SELENE global and polar laser altimeter data are explained on a separate [Obtaining Kaguya DEM data](Obtaining%20Kaguya%20DEM%20data) page. If you click the **_DEM info_** button in the the [DEM Options](DEM%20Options) window you should, after a successful load of the Kaguya DEM's see information similar to the following:  

*   [LALT_GGT_MAP.IMG](http://ltvt.wikispaces.com/file/view/LALT_GGT_MAP_DEM_info.txt) _global DEM_
*   [LALT_GT_NP_IMG.IMG](http://ltvt.wikispaces.com/file/view/LALT_GT_NP_IMG_DEM_info.txt) _north polar DEM_
*   [LALT_GT_SP_IMG.IMG](http://ltvt.wikispaces.com/file/view/LALT_GT_SP_IMG_DEM_info.txt) _south polar DEM_

* * *

<a name="LOLA"></a>  

## <a name="Sources of Planetary DEM Data-LRO/LOLA Moon DEMs"></a>LRO/LOLA Moon DEMs

Data from the LOLA instrument on NASA's [LRO](http://the-moon.us/wiki/LRO) spacecraft began becoming publicly available on March 15, 2010 and can be accessed via the [PDS website](http://pds-geosciences.wustl.edu/missions/lro/lola.htm). Like other LRO data they are scheduled to be released at three month intervals, each update representing data acquired six months or more before. LTVT can read only the "_gridded_" datasets, for which data covering the period 2009-07-13 through 2009-12-17 became available in March 2010 at the primary [MIT LOLA node](http://imbrium.mit.edu/DATA/LOLA_GDR) which the other site [archives and mirrors](http://imbrium.mit.edu/ERRATA.TXT) at three month intervals. Since the data are the same, but delayed, there does not seem any advantage to using the [PDS site](ftp://pds-geosciences.wustl.edu/lro/lro-l-lola-3-rdr-v1/lrolol_1xxx/data/lola_gdr/).  

The .IMG and .LBL files at the [MIT LOLA node](http://imbrium.mit.edu/DATA/LOLA_GDR) that LTVT can read are found in two sub-directories -- one with "[Cylindrical](http://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/)" format files (grid arranged by lon-lat) and one with "[Polar](http://imbrium.mit.edu/DATA/LOLA_GDR/POLAR/IMG/)" sets (grid centered on pole and arranged by distance). These directories also contain "LDEC" files, which are tabulations of the count of raw data measurements on which each grid point is based. These are not relevant to LTVT can which can read only the "*.IMG" (and their associated "*.LBL") files.  

LTVT ([versions 0_21_2](LTVT%20Download) from March 16th and later) _**can read**_ the global DEM's with names like:  

*   [LDEM_4.IMG](http://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/LDEM_4.IMG) (2 MB)
*   [LDEM_16.IMG](http://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/LDEM_16.IMG) (32 MB)
*   [LDEM_64.IMG](http://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/LDEM_64.IMG) (506 MB)

_provided_ you download the corresponding PDS "label" files which LTVT must read to decipher the format of the data they contain:  

*   [LDEM_4.LBL](http://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/LDEM_4.LBL)
*   [LDEM_16.LBL](http://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/LDEM_16.LBL)
*   [LDEM_64.LBL](http://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/LDEM_64.LBL)

_and_ place them in the same directory with the *.IMG file.  

The files listed above represent the topography of the entire Moon, in simple cylindrical projection, at 4, 16 and 64 samples per degree. The 64 samples per degree spacing provides approximately one point every 500 meters in latitude.  

When correctly loaded, the LTVT [DEM Options](DEM%20Options) menu should describe the files in a manner similar to the following:  

*   [LDEM_4 DEM info](http://ltvt.wikispaces.com/file/view/LOLA_LDEM_4-DEM_info.txt)
*   [LDEM_16 DEM info](http://ltvt.wikispaces.com/file/view/LOLA_LDEM_16-DEM_info.txt)
*   [LDEM_64 DEM info](http://ltvt.wikispaces.com/file/view/LOLA_LDEM_64-DEM_info.txt)

The "Cylindrical" directory also includes large gridded DEM files with names like LDEM_256_0_180_0N_90N.IMG. These cover limited rectangular ranges of longitude and latitude at higher resolution than the global DEM's -- in the example, 0 to 180° in east longitude and 0 to +90° in north latitude at 256 pixels per degree. LTVT _**should**_ be able to read these, but that has not yet been checked.  
<a name="LOLA_polar_DEMS"></a>  
LTVT ([versions 0_21_2](LTVT%20download) from March 20, 2010 and later) _**can also read**_ the *.IMG files in the "[Polar](http://imbrium.mit.edu/DATA/LOLA_GDR/POLAR/IMG/)" directory (which are gridded in polar stereographic projection). Again, the corresponding *.LBL files have to be downloaded and placed in the same directory. These files represent the topography in limited zones around the poles (where the sampling available from LRO's polar orbits is more complete) at higher resolution -- to as fine as 5 meters per step. The file names denote the longitude range and scale (again, only the "LDEM" files are wanted, the "LDEC" ones can be ignored). For example, for the topography from 75°N to the north pole with a point every 240 meters, download:  

*   [LDEM_75N_240M.IMG](http://imbrium.mit.edu/DATA/LOLA_GDR/POLAR/IMG/LDEM_75N_240M.IMG) (28 MB)

and the associated label file:  

*   [LDEM_75N_240M.LBL](http://imbrium.mit.edu/DATA/LOLA_GDR/POLAR/IMG/LDEM_75N_240M.LBL)

<a name="LOLA_bugs"></a>  
The internal format of the *.LBL files has gone through a number of iterations, and LTVT has attempted to keep up with the changes. See [LOLA LBL corrections](LOLA%20LBL%20corrections) for errors that needed to be corrected by hand in some of the early postings. Recent uploads have not suffered from these problems and should be usable without alteration.  

Note that the size of the gridded files is determined by the grid spacing, and hence does not change as new data is added. The effect of the new data is to increase the accuracy of the values stated for the grid points (many of which have to be guessed at when the data are incomplete).  

The 16 points per pixel DEM from March 2010 has been transformed to a [gray scale](Additional%20Textures#LOLA_Global) texture suitable for display with LTVT or other programs. The MIT site also has color-coded texture maps intended for use with [Celestia](http://imbrium.mit.edu/EXTRAS/CELESTIA/).  

As an example of use of the polar data, here is the area around the Moon's north pole covered by LDEM_75N_240M.IMG:  

*   [![external image LTVT_LOLA_LDEM_75N_240M.JPG?size=64](files/external-39e3ae61ce768b22b4dd432fd67bb966http://ltvt.wikispaces.com/file/thumbnail/LTVT_LOLA_LDEM_75N_240M.JPG?size=64 "external image LTVT_LOLA_LDEM_75N_240M.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/LTVT_LOLA_LDEM_75N_240M.JPG) _(the direction towards Earth is up)_

In the horizontal and vertical directions, the DEM covers the range from 75°N to the pole (90°N) with a resolution of 240 meters/pixel at the pole (the scale of stereographic projections is uniform and linear in neither latitude nor surface distance). Since the DEM is provided as a square array of LOLA data, it includes topography at the corners which is at latitudes lower than 75°N. The source of solar illumination has been manually raised to 20°N (a value far beyond that it reaches in nature) to make detail within the craters visible.  

As another example, here is the area around the Moon's north pole covered by LTVT_LOLA_LDEM_875S_20M.IMG showing the area within 2.5° of the south pole (that is, latitudes greater than 87.5°S) at 20 meters/pixel:  

*   [![external image LTVT_LOLA_LDEM_875S_20M.JPG?size=64](files/external-69ccbcce2d01c9475367f3fac1f82ba1http://ltvt.wikispaces.com/file/thumbnail/LTVT_LOLA_LDEM_875S_20M.JPG?size=64 "external image LTVT_LOLA_LDEM_875S_20M.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/LTVT_LOLA_LDEM_875S_20M.JPG) _(the direction towards Earth is down)_

Here the source of solar illumination has been manually set to 20°S make detail within the craters visible more visible than it ever is in nature.  

Here is a detail from that DEM, showing the region around [Shackleton](http://the-moon.us/wiki/Shackleton) at much higher resolution. The white lines mark the meridians crossing at the [South pole](http://the-moon.us/wiki/South+Pole). The numerous scratch-like streaks presumably arise from mismatch between data obtained on different orbits:  

*   [![external image LTVT_LOLA_LDEM_875S_20M_Shackleton.JPG?size=64](files/external-c2c988fb1efc2ccf8333002de45c40ebhttp://ltvt.wikispaces.com/file/thumbnail/LTVT_LOLA_LDEM_875S_20M_Shackleton.JPG?size=64 "external image LTVT_LOLA_LDEM_875S_20M_Shackleton.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/LTVT_LOLA_LDEM_875S_20M_Shackleton.JPG)

As a further example of the digital artifacts resulting from the as-yet incomplete filling of the grids with data, especially near the Moon's equator, this simulation of [Proclus](http://the-moon.us/wiki/Proclus) artificially lit from the south shows a clear band of no data (highlighted by yellow lines) to the west of the central crater, and another less prominent one running through the crater:  

*   [![external image Proclus_lit_from_south-LOLA_LDEM64_as_of_2010Mar27.JPG?size=64](files/external-bd5b41980f7ddc6dac6491a1b62260f6http://ltvt.wikispaces.com/file/thumbnail/Proclus_lit_from_south-LOLA_LDEM64_as_of_2010Mar27.JPG?size=64 "external image Proclus_lit_from_south-LOLA_LDEM64_as_of_2010Mar27.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Proclus_lit_from_south-LOLA_LDEM64_as_of_2010Mar27.JPG)

Between these are strips where the orbital tracks were more closely spaced and the data approaches its ultimate density (and level of detail).  

The files on the MIT site with extensions of *.JP2 and *.GDR represent the same data in alternative formats. The *.JP2 files are reportedly identical to the *.IMG files, but saved with JPEG2000 compression. In theory they can be downloaded in a shorter time, then de-compressed to the *.IMG format on the user's computer. However care would have to be exercised that the resulting *.IMG format agrees with that specified in the *.LBL file (signed versus unsigned integers, byte order, and so on). Otherwise the *.LBL file would have to be edited for LTVT to operate correctly.  

LRO is also producing lunar DEM's of selected areas by stereo mapping of [LROC](http://lroc.sese.asu.edu/) photography (similar to the Mars [HIRISE DEM's](Sources%20of%20Planetary%20DEM%20Data#HIRISE) mentioned below and the Kaguya Terrain Camera ones sometimes shown on [LPOD](http://the-moon.us/wiki)), but these do not seem to have been publicly released.  

* * *

## <a name="Sources of Planetary DEM Data-Historic Moon DEMs on Lunar Consortium Page"></a>Historic Moon DEMs on Lunar Consortium Page

These files can be downloaded from the [Topography](http://astrogeology.usgs.gov/Projects/LunarConsortium/#Topography) section on the Lunar Consortium webpage.  

The reference information is embedded in the binary files, so the "Label" downloads are not needed.  

### <a name="Sources of Planetary DEM Data-Historic Moon DEMs on Lunar Consortium Page-Apollo Near and Farside DEM's"></a>Apollo Near and Farside DEM's

The following two DEMs cover the area photographed by the mapping cameras on Apollo 15-17\. They may possibly have been produced by USGS scientist Sherman Wu in connection with the work described in his 1985 paper "Topographic Mapping of the Moon" (_Earth, Moon and Planets_ 32, 165-172). They are at 64 pixels per degree, compared to 16 pixels per degree for the Kaguya global DEM. However they have large systematic errors, and (the like the Kaguya DEM's) omit some small details.  

If they are indeed the work of Wu then the heights listed in the file are most likely referenced to his complex and slowly undulating lunar "datum" surface, rather than to a fixed radius sphere. Here is a Mercator projection of Wu's reference surface, with 50 m contour lines, which can be loaded into LTVT with the [LTO Chart Loader](LTO%20Chart%20Loader):  

*   [![external image Wu1984_lunar_datum_mercator.jpg?size=64](files/external-b4ccb229dfa3e133d1198253b3c38b53http://ltvt.wikispaces.com/file/thumbnail/Wu1984_lunar_datum_mercator.jpg?size=64 "external image Wu1984_lunar_datum_mercator.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/Wu1984_lunar_datum_mercator.jpg)

#### <a name="Sources of Planetary DEM Data-Historic Moon DEMs on Lunar Consortium Page-Apollo Near and Farside DEM's-Nearside"></a>Nearside

*   Filename: apo_near.img (74720 kb)
*   LTVT [DEM info](http://ltvt.wikispaces.com/file/view/apo_near-DEM_info.txt)
*   DEM converted to 255 level grayscale texture (lowest point = 0; highest point = 255) -- can be loaded as "Texture 3" in LTVT:  
    [![external image apo_near_grayscale_Lon-65to%2B90_Lat%2B30to-30.jpg?size=64](files/external-50c9178eeef130c71cbc2e6f66351f52http://ltvt.wikispaces.com/file/thumbnail/apo_near_grayscale_Lon-65to%2B90_Lat%2B30to-30.jpg?size=64 "external image apo_near_grayscale_Lon-65to%2B90_Lat%2B30to-30.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/apo_near_grayscale_Lon-65to%2B90_Lat%2B30to-30.jpg)
*   Examples: Nearside orthographic view compared to Wu reference surface:

<table class="wiki_table">

<tbody>

<tr>

<td>apo_near  
</td>

<td>Wu (1985)  
</td>

</tr>

<tr>

<td>[![external image Apo_near_LTVT.JPG?size=64](files/external-f7215ff7641db03fa1ac25b4cd697b50http://ltvt.wikispaces.com/file/thumbnail/Apo_near_LTVT.JPG?size=64 "external image Apo_near_LTVT.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Apo_near_LTVT.JPG)  
</td>

<td>[![external image Wu1984_datum_LTVT_Image_nearside.JPG?size=64](files/external-e8c66e2237f378d9a222ab256820f5b4http://ltvt.wikispaces.com/file/thumbnail/Wu1984_datum_LTVT_Image_nearside.JPG?size=64 "external image Wu1984_datum_LTVT_Image_nearside.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Wu1984_datum_LTVT_Image_nearside.JPG)  
</td>

</tr>

</tbody>

</table>

*   As a further example, here is a simulation of the [Barry Simon](http://www.cloudynights.com/ubbarchive/showflat.php/Cat/0/Number/530334/) photo of the "O'Neill's Bridge" phenomenon in Mare Crisium, which may be compared to the result obtained using the lower resolution Kaguya DEM:

<table class="wiki_table">

<tbody>

<tr>

<td>Barry Simon  
</td>

<td>Kaguya  
</td>

<td>apo_near  
</td>

</tr>

<tr>

<td>[![external image LTVT_ONeills_bridge_BarrySimon_1_reference.jpg?size=64](files/external-414713a47c21e96b57b779bc66729687http://ltvt.wikispaces.com/file/thumbnail/LTVT_ONeills_bridge_BarrySimon_1_reference.jpg?size=64 "external image LTVT_ONeills_bridge_BarrySimon_1_reference.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/LTVT_ONeills_bridge_BarrySimon_1_reference.jpg)  
</td>

<td>[![external image LTVT_ONeills_bridge_BarrySimon_1.jpg?size=64](files/external-54216f8f44bd7a05341cc0a06f9b8903http://ltvt.wikispaces.com/file/thumbnail/LTVT_ONeills_bridge_BarrySimon_1.jpg?size=64 "external image LTVT_ONeills_bridge_BarrySimon_1.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/LTVT_ONeills_bridge_BarrySimon_1.jpg)  
</td>

<td>[![external image LTVT_ONeills_bridge_BarrySimon_1_Simulation_Apo_near.JPG?size=64](files/external-5f600bbc603c5355a39d750ac695149bhttp://ltvt.wikispaces.com/file/thumbnail/LTVT_ONeills_bridge_BarrySimon_1_Simulation_Apo_near.JPG?size=64 "external image LTVT_ONeills_bridge_BarrySimon_1_Simulation_Apo_near.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/LTVT_ONeills_bridge_BarrySimon_1_Simulation_Apo_near.JPG)  
</td>

</tr>

</tbody>

</table>

*   neither DEM is perfect.

#### <a name="Sources of Planetary DEM Data-Historic Moon DEMs on Lunar Consortium Page-Apollo Near and Farside DEM's-Farside"></a>Farside

*   Filename: apo_far.img (52814 kb)
*   LTVT [DEM info](http://ltvt.wikispaces.com/file/view/Apo_far-DEM_info.txt)
*   DEM converted to 255 level grayscale texture (lowest point = 0; highest point = 255) -- can be loaded as "Texture 3" in LTVT:  
    [![external image apo_far_grayscale_Lon%2B90to%2B200_Lat%2B30to-30.jpg?size=64](files/external-edf09aa74d358e8183ab8bf7607b583ahttp://ltvt.wikispaces.com/file/thumbnail/apo_far_grayscale_Lon%2B90to%2B200_Lat%2B30to-30.jpg?size=64 "external image apo_far_grayscale_Lon%2B90to%2B200_Lat%2B30to-30.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/apo_far_grayscale_Lon%2B90to%2B200_Lat%2B30to-30.jpg)
*   Example: Farside orthographic view compared to Wu reference surface:

<table class="wiki_table">

<tbody>

<tr>

<td>apo_far  
</td>

<td>Wu (1985)  
</td>

</tr>

<tr>

<td>[![external image Apo_far_LTVT.JPG?size=64](files/external-38d15513fae98976fb35addd964878d0http://ltvt.wikispaces.com/file/thumbnail/Apo_far_LTVT.JPG?size=64 "external image Apo_far_LTVT.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Apo_far_LTVT.JPG)  
</td>

<td>[![external image Wu1984_datum_LTVT_Image_farside.JPG?size=64](files/external-693ce96f648a3d73ac1639a7e13b7e6chttp://ltvt.wikispaces.com/file/thumbnail/Wu1984_datum_LTVT_Image_farside.JPG?size=64 "external image Wu1984_datum_LTVT_Image_farside.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Wu1984_datum_LTVT_Image_farside.JPG)  
</td>

</tr>

</tbody>

</table>

### <a name="Sources of Planetary DEM Data-Historic Moon DEMs on Lunar Consortium Page-Other"></a>Other

The Lunar Consortium also has these two files of much lower resolution and unknown origin:  

*   Filename: comb_alt.img (2031 kb)
*   LTVT [DEM info](http://ltvt.wikispaces.com/file/view/comb_alt-DEM_info.txt)
*   DEM converted to 255 level grayscale texture (lowest point = 0; highest point = 255) -- can be loaded as "Texture 3" in LTVT:  
    [![external image comb_alt_grayscale_Lon-180to%2B180_Lat%2B90to-90.jpg?size=64](files/external-43f291faf1635bdb9d15380d8c5fe09chttp://ltvt.wikispaces.com/file/thumbnail/comb_alt_grayscale_Lon-180to%2B180_Lat%2B90to-90.jpg?size=64 "external image comb_alt_grayscale_Lon-180to%2B180_Lat%2B90to-90.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/comb_alt_grayscale_Lon-180to%2B180_Lat%2B90to-90.jpg)

*   Filename: apo_lalt.img (567 kb)
*   LTVT [DEM info](http://ltvt.wikispaces.com/file/view/apo_lalt-DEM_info.txt)
*   DEM converted to 255 level grayscale texture (lowest point = 0; highest point = 255) -- can be loaded as "Texture 3" in LTVT:  
    [![external image apo_lalt_grayscale_Lon-180to%2B180_Lat%2B50to-50.jpg?size=64](files/external-4c82a48797cbb8d4028e5e7263f76bf5http://ltvt.wikispaces.com/file/thumbnail/apo_lalt_grayscale_Lon-180to%2B180_Lat%2B50to-50.jpg?size=64 "external image apo_lalt_grayscale_Lon-180to%2B180_Lat%2B50to-50.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/apo_lalt_grayscale_Lon-180to%2B180_Lat%2B50to-50.jpg)

* * *

## <a name="Sources of Planetary DEM Data-USGS Pig-Pen"></a>USGS Pig-Pen

Files in the USGS [FTP](ftp://pdsimage2.wr.usgs.gov/pub/pigpen/moon/topo/Apollo) "Pig pen".  

These generally have to be downloaded as zipped folders, which will be found to contain within them (often in a subfolder) the files described below.  

<a name="ApolloHistoric"></a>  

### <a name="Sources of Planetary DEM Data-USGS Pig-Pen-Historic Moon DEMs in the Pig Pen"></a>Historic Moon DEMs in the Pig Pen

The following set of files found in the "Historic" folder are in an old "Band-Interleaved-by-Line" format and needs a set of three files (the DEM plus two auxilliary files, all of which must be in the same directory).  

*   *.bil is the DEM data
*   *.blw defines the range of longitude and latitude
*   *.hdr defines the data format

---  

This DEM is present, but is simply a transcription into .BIL format of the "apo_near.img" file available on the Lunar Consortium page (see above)  

*   Apo_near.bil (74420 kb)
*   Apo_near.blw
*   Apo_near.hdr

The following DEMs do not seem to be found elsewhere :  
<a name="HadleyRilleOld"></a>  

#### <a name="Sources of Planetary DEM Data-USGS Pig-Pen-Historic Moon DEMs in the Pig Pen-Hadley Rille DEM"></a>Hadley Rille DEM

Nice DEM of Apollo site at Hadley Rille, apparently based on Apollo stereo imagery (producer unknown)  

*   hdrl_dem.bil (26135 kb)
*   hdrl_dem.blw
*   hdrl_dem.hdr
*   hdrl_dem.stx (extra file which LTVT will read, if present, listing the minimum and maximum heights in the file)

*   LTVT [DEM info](http://ltvt.wikispaces.com/file/view/Hadley_DEM_info.txt)
*   DEM converted to 255 level grayscale texture (lowest point = 0; highest point = 255) -- can be loaded as "Texture 3" in LTVT:
    *   [![external image hdrl_dem_grayscale_Lon%2B2.446179to%2B3.652510_Lat%2B26.829999to%2B25.623668.jpg?size=64](files/external-6a0aa875f1029600e3b242c71ecdcb5ehttp://ltvt.wikispaces.com/file/thumbnail/hdrl_dem_grayscale_Lon%2B2.446179to%2B3.652510_Lat%2B26.829999to%2B25.623668.jpg?size=64 "external image hdrl_dem_grayscale_Lon%2B2.446179to%2B3.652510_Lat%2B26.829999to%2B25.623668.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/hdrl_dem_grayscale_Lon%2B2.446179to%2B3.652510_Lat%2B26.829999to%2B25.623668.jpg)
*   Examples: simulation compared to Lunar Orbiter V photo

<table class="wiki_table">

<tbody>

<tr>

<td>LO-V-105M  
</td>

<td>hdrl_dem.bil  
</td>

</tr>

<tr>

<td>[![external image Hadley_LO-V-105M.jpg?size=64](files/external-f63dfe33506da79dcc36757314bf3745http://ltvt.wikispaces.com/file/thumbnail/Hadley_LO-V-105M.jpg?size=64 "external image Hadley_LO-V-105M.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/Hadley_LO-V-105M.jpg)  
</td>

<td>[![external image Hadley_LO-V-105M_simulation.jpg?size=64](files/external-2745ae116976cbaa151cd0c9f5473d69http://ltvt.wikispaces.com/file/thumbnail/Hadley_LO-V-105M_simulation.jpg?size=64 "external image Hadley_LO-V-105M_simulation.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/Hadley_LO-V-105M_simulation.jpg)  
</td>

</tr>

</tbody>

</table>

#### <a name="Sources of Planetary DEM Data-USGS Pig-Pen-Historic Moon DEMs in the Pig Pen-Taurus-Littrow DEM"></a>Taurus-Littrow DEM

Nice DEM of Apollo site in Taurus-Littrow, apparently based on Apollo stereo imagery (producer unknown)  

*   litt_dem.bil (38865 kb)
*   litt_dem.blw
*   litt_dem.hdr
*   litt_dem.stx (extra file which LTVT will read, if present, listing the minimum and maximum heights in the file)

*   LTVT [DEM info](http://ltvt.wikispaces.com/file/view/Littrow_DEM_info.txt)
*   DEM converted to 255 level grayscale texture (lowest point = 0; highest point = 255) -- can be loaded as "Texture 3" in LTVT:
    *   [![external image litt_dem_grayscale_Lon%2B29.904445to%2B31.477203_Lat%2B20.853697to%2B19.386834.jpg?size=64](files/external-bbd69571e309e2a8ffb52245dec8834bhttp://ltvt.wikispaces.com/file/thumbnail/litt_dem_grayscale_Lon%2B29.904445to%2B31.477203_Lat%2B20.853697to%2B19.386834.jpg?size=64 "external image litt_dem_grayscale_Lon%2B29.904445to%2B31.477203_Lat%2B20.853697to%2B19.386834.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/litt_dem_grayscale_Lon%2B29.904445to%2B31.477203_Lat%2B20.853697to%2B19.386834.jpg)
*   Examples: simulation compared to Apollo 17 Metric photo

<table class="wiki_table">

<tbody>

<tr>

<td>AS17-M-0597  
</td>

<td>litt_dem.bil  
</td>

</tr>

<tr>

<td>[![external image Littrow_AS17-M-0597.JPG?size=64](files/external-91a08a4a7af788271e57beca338b7a7ehttp://ltvt.wikispaces.com/file/thumbnail/Littrow_AS17-M-0597.JPG?size=64 "external image Littrow_AS17-M-0597.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Littrow_AS17-M-0597.JPG)  
</td>

<td>[![external image Littrow_AS17-M-0597_simulation.JPG?size=64](files/external-aee0c452b481ead031ee360984dceb68http://ltvt.wikispaces.com/file/thumbnail/Littrow_AS17-M-0597_simulation.JPG?size=64 "external image Littrow_AS17-M-0597_simulation.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Littrow_AS17-M-0597_simulation.JPG)  
</td>

</tr>

</tbody>

</table>

### <a name="Sources of Planetary DEM Data-USGS Pig-Pen-New USGS Apollo stereo DEMs in Pig Pen"></a>New USGS Apollo stereo DEMs in Pig Pen

Links to these can be found under "Topography" on the [Moon Downloads](http://webgis.wr.usgs.gov/pigwad/down/moon_dl.htm).  
<a name="HadleyRille2007"></a>  

#### <a name="Sources of Planetary DEM Data-USGS Pig-Pen-New USGS Apollo stereo DEMs in Pig Pen-Newer Hadley Rille DEM"></a>Newer Hadley Rille DEM

The "[Apollo_15_Hadley_Jan_2007](ftp://pdsimage2.wr.usgs.gov/pub/pigpen/moon/topo/apollo/apollo15_2007/)" folder contains a Hadley Rille DEM constructed by stereo mapping of Apollo Metric (high resolution) and Panoramic (even higher resolution) images.  

They are in the "ISIS_images" subfolder of "Apollo_15_Hadley_Jan_2007" (note: there is also a subfolder "Figures" which contains a couple of papers explaining how these were produced) including [Lunar Mapping with Digitized Apollo and Lunar Orbiter Imagery](http://www.dlr.de/pf/en/Portaldata/6/Resources/dokumente/isprs/Rosiek.pdf) (PDF).  

*   hadley_met_dem_equi.cub (20938 kb)
*   LTVT [DEM info](http://ltvt.wikispaces.com/file/view/hadley_met_dem_equi-DEM_info.txt)

*   hadley_pan_dem_equi.cub (54012 kb)
*   LTVT [DEM info](http://ltvt.wikispaces.com/file/view/hadley_pan_dem_equi-DEM_info.txt)

*   Examples: here is the same area simulated for comparison with the Lunar Orbiter image in connection with the "historic" Hadley Rille DEM mentioned above

<table class="wiki_table">

<tbody>

<tr>

<td>Metric DEM  
</td>

<td>Panoramic DEM  
</td>

</tr>

<tr>

<td>[![external image Hadley_LO-V-105M_2007_met_simulation.jpg?size=64](files/external-c65f8b09c298edfc461f639f812dd703http://ltvt.wikispaces.com/file/thumbnail/Hadley_LO-V-105M_2007_met_simulation.jpg?size=64 "external image Hadley_LO-V-105M_2007_met_simulation.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/Hadley_LO-V-105M_2007_met_simulation.jpg)  
</td>

<td>[![external image Hadley_LO-V-105M_2007_pan_simulation.jpg?size=64](files/external-7729f4480fa3b1873b7ab43fe3963c0fhttp://ltvt.wikispaces.com/file/thumbnail/Hadley_LO-V-105M_2007_pan_simulation.jpg?size=64 "external image Hadley_LO-V-105M_2007_pan_simulation.jpg?size=64")](http://ltvt.wikispaces.com/file/detail/Hadley_LO-V-105M_2007_pan_simulation.jpg)  
</td>

</tr>

</tbody>

</table>

The DEM based on the Panoramic camera images, especially, seems to be a distinct improvement over the "historic" effort in terms of the accuracy of fine detail, as well as covering a larger area (only a part of which is shown here). Although the agreement with the observation is good, it should perhaps be noted that the height to which the elevation deviations are referenced is not clearly specified in the documentation. It is quite possible that the numbers given in the DEM files are referenced to a surface other than the sphere that LTVT assumes, in which case there may be a slight overall tilt or warping of the surface that LTVT is not reproducing.  

--  

Even newer Apollo stereo DEM's related to a March 2010 Lunar and Planetary Conference [paper](http://www.lpi.usra.edu/meetings/lpsc2010/pdf/2506.pdf) (PDF) can also be found on the Pig Pen FTP site. Obtaining these DEM's requires downloading extremely large zipped files containing many subfolders only one of which contains the file of interest.  

#### <a name="Sources of Planetary DEM Data-USGS Pig-Pen-New USGS Apollo stereo DEMs in Pig Pen-Aristarchus 1"></a>Aristarchus 1

Schroters Valley Cobra Head in "ISIS" subfolder of "[Aristarchus 1](ftp://pdsimage2.wr.usgs.gov/pub/pigpen/moon/topo/apollo/aristarchus_1/FIGURES/aristarchus_1_layout_small_EAST.jpg)"  

*   DEM_5m_Apollo_pan_Aristarchus_1.cub (665805 kb)

*   LTVT [DEM info](http://ltvt.wikispaces.com/file/view/DEM_5m_Apollo_pan_Aristarchus_1_DEM_info.txt)
*   Examples: simulation compared to Lunar Orbiter V photo

<table class="wiki_table">

<tbody>

<tr>

<td>LO-V-204M  
</td>

<td>Aristarchus 1  
</td>

</tr>

<tr>

<td>[![external image Aristarchus1_LO-V_204.JPG?size=64](files/external-c0ad3bb81bf0c00beffa0698f7373140http://ltvt.wikispaces.com/file/thumbnail/Aristarchus1_LO-V_204.JPG?size=64 "external image Aristarchus1_LO-V_204.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Aristarchus1_LO-V_204.JPG)  
</td>

<td>[![external image Aristarchus1_LO-V_204_simulation.JPG?size=64](files/external-3bdeed6f0ea68051adaba7e2981df647http://ltvt.wikispaces.com/file/thumbnail/Aristarchus1_LO-V_204_simulation.JPG?size=64 "external image Aristarchus1_LO-V_204_simulation.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Aristarchus1_LO-V_204_simulation.JPG)  
</td>

</tr>

</tbody>

</table>

#### <a name="Sources of Planetary DEM Data-USGS Pig-Pen-New USGS Apollo stereo DEMs in Pig Pen-Tsiolkovskiy"></a>Tsiolkovskiy

Farside crater Tsiolkovskiy in "ISIS" subfolder of "[Tsiolkovskiy](ftp://pdsimage2.wr.usgs.gov/pub/pigpen/moon/topo/apollo/tsiolkovskiy/)":  

*   Tsiolkovskiy_DEM_5m.cub (939,908 kb)

*   LTVT [DEM info](http://ltvt.wikispaces.com/file/view/Tsiolkovskiy_DEM_5m_DEM_info.txt)
*   Example: aerial view rendered with LTVT
    *   [![external image Tsiolkovskiy_DEM_5m_LTVT.JPG?size=64](files/external-fed50ef700b58fc40ee05a364fde6bd6http://ltvt.wikispaces.com/file/thumbnail/Tsiolkovskiy_DEM_5m_LTVT.JPG?size=64 "external image Tsiolkovskiy_DEM_5m_LTVT.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Tsiolkovskiy_DEM_5m_LTVT.JPG)

#### <a name="Sources of Planetary DEM Data-USGS Pig-Pen-New USGS Apollo stereo DEMs in Pig Pen-Aristarchus 2"></a>Aristarchus 2

Note: LTVT will currently reject the following file because the data are stored in a "Tiled" format:  

North of Aristarchus in "ISIS" subfolder of "[Aristarchus 2](ftp://pdsimage2.wr.usgs.gov/pub/pigpen/moon/topo/apollo/aristarchus_2/FIGURES/Aristarchus_2_layout_small_EAST.jpg)"  

*   DEM_3m_Apollo_pan_Aristarchus_2.cub (1382468 kb)

* * *

<a name="Mars"></a>  

## <a name="Sources of Planetary DEM Data-DEM's for Mars"></a>DEM's for Mars

### <a name="Sources of Planetary DEM Data-DEM's for Mars-MOLA global Mars laser altimeter DEMs"></a>MOLA global Mars laser altimeter DEMs

There are global DEMs of Mars are moderate resolution, and in tiled sections at still higher resolution on the MOLA [gridded data](http://pds-geosciences.wustl.edu/missions/mgs/megdr.html) PDS website  

Notes  
1\. In each folder a variety of formats are provided including deviations from the best-fit-ellipsoid. LTVT wants the file giving radial distances from the center of Mars.  

2\. The "label file" with the information about the range of lon/lat, etc. is detached from the ".img" file. Ask LTVT for the ".img" file, but it will complain if it can't find the corresponding ".lbl" file in the same directory.  

3\. If rendered in 3D, be sure you have done a "Tools...Change target planet...Mars" beforehand -- otherwise LTVT will plot the surface at its Martian radius, which will be far outside the radius of the normal lunar circle. This works the other way as well: the Kaguya DEM rendered with the current planet = Mars will be quite small on the screen, since the radii found in the Kaguya file are much smaller than Martian radius used to scale the Zoom=1 LTVT rendering.  

4\. Planet-wide grayscale textures for Mars coding the MOLA heights to intensities can be obtained (along with other Mars textures) from Map-a-Planet.  

Examples:  

*   Global Mars DEM at 16 pixels per degree in the [meg016 folder](http://pds-geosciences.wustl.edu/geo/mgs-m-mola-5-megdr-l3-v1/mgsl_300x/meg016/)

*   Download:
    *   megr90n000eb.img (32400 kb)
    *   megr90n000eb.lbl

*   LTVT [DEM info](http://ltvt.wikispaces.com/file/view/megr90n000eb_DEM_info.txt)
*   Example: orthographic (2D) view of one side of Mars with selected features labeled  
    [![external image MOLA_DEM_example.JPG?size=64](files/external-8c29d6e9e27f49646108a503c7cefe86http://ltvt.wikispaces.com/file/thumbnail/MOLA_DEM_example.JPG?size=64 "external image MOLA_DEM_example.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/MOLA_DEM_example.JPG)

*   Global Mars DEM at 32 pixels per degree in the [meg032 folder](http://pds-geosciences.wustl.edu/geo/mgs-m-mola-5-megdr-l3-v1/mgsl_300x/meg032/)

*   Download:
    *   megr90n000fb.img (129600 kb)
    *   megr90n000fb.lbl

*   LTVT [DEM info](http://ltvt.wikispaces.com/file/view/megr90n000fb_DEM_info.txt)

<a name="MarsFlattening"></a>  

*   Example: polar flattening demonstrated by comparison of 3D DEM rendering to projection of fixed radius (3389.5 km) sphere of the IAU Martian longitude/latitude grid

<table class="wiki_table">

<tbody>

<tr>

<td>North pole  
</td>

<td>West limb  
</td>
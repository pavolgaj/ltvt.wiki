## Table of Contents

* [Description](#Description)
* [Available Dot Files](#Available-Dot-Files)
   * [IAU Named Lunar Features](#IAU-Named-Lunar-Features)
   * [Control Points](#Control-Points)
   * [Topography/Elevations](#Topography-Elevations)
   * [Landing Site Related](#Landing-Site-Related)
   * [Lunar Reconnaissance Orbiter Camera](#Lunar-Reconnaissance-Orbiter-Camera)
   * [Domes](#Domes)
   * [Others](#Others)
   * [IAU Named Features on Other Planets](#IAU-Named-Features-on-Other-Planets)
   * [External Sources](#External-Sources)
   * [For the Future](#For-the-Future)

## <a name="Description"></a>Description

Dot files make possible the overlay of information and the identification of features in the textures and images displayed with LTVT. They are simple text files with the items of information (name, position, size and feature type) separated by commas.  

## <a name="Available-Dot-Files"></a>Available Dot Files

_(note: most of these files have additional information incorporated as comments at the top of the file. To view this, open the [CSV files](editing%20CSV%20files) with a text processor, such as Notepad or Wordpad.)_  
<a name="IAUNamedFeatures"></a>  

### <a name="IAU-Named-Lunar-Features"></a>IAU Named Lunar Features

*   The main list of IAU-named features for use with LTVT is distributed on the [LTVT Download](LTVT%20Download) page. It flags certain prominent landmarks on both the Moon's near and far sides for display when the LTVT feature size threshold is set to -1.

The following files are alternate versions current as of 8 Nov 2010\. They include information in the IAU's "name origin" field which can be [displayed](Additional%20Information%20about%20Nearest%20Dot) by LTVT_v0_21 and higher, and the unique IAU feature number which permits web links to the IAU Gazetteer pages in LTVT_v0_21 and higher. They also include new IAU lunar coordinates and diameters that appeared on the IAU site on [18 October 2010](http://astrogeology.usgs.gov/HotTopics/index.php?/archives/411-Lunar-Coordinates-Now-Available-in-ULCN-2005.html).  

*   [Named_Lunar_Features_for_map_labeling.csv](files/Named_Lunar_Features_for_map_labeling.csv) _(<span style="color: #ff0000;">rev. 18 Dec 2012</span>)_ This is a variant of the IAU list that was used for preparing photographic [sectional maps](http://the-moon.us/wiki/R%C3%BCkl%20Index%20Map) of the Moon on _the-Moon Wiki_. All primary feature names are flagged and alphabetized, but the Apollo Landing site names are placed after the others, and the letter craters at the very end. The result is that if dots are added with a [threshold diameter](Dot%20Preferences) of "-1", all primary IAU-named feature names in the current map area will be labeled (subject to the possibility of more than one falling at the same pixel location, in which case the name appearing first in the list be printed). With a threshold of "0", all IAU names are printed, including the lettered craters.
*   [Named_Lunar_Features_S-T_field_map_craters_flagged.csv](files/Named_Lunar_Features_S-T_field_map_craters_flagged.csv) _(<span style="color: #ff0000;">rev. 18 Dec 2012</span>)_ is an alternative version of the complete IAU list prepared by Henrik Bondo that flags the names appearing on the _[Sky and Telescope's Field Map of the Moon](http://www.amazon.com/Sky-Telescopes-Field-Map-Moon/dp/1931559228)_. This is handy for automatically labeling this particular set of noteworthy features, then exploring the many remaining named features by setting the size threshold to a different value. Please note that it covers only the nearside of the Moon, and several classes of features labeled on the S&T map have been omitted because their long and skinny shapes are not accurately represented by the circles drawn by LTVT: this includes all those whose names start with Catena, Dorsa, Dorsum, Lacus, Montes, Oceanus, Palus, Rima, Rimae, Rupes, Sinus and Vallis.

<a name="ControlPoints"></a>  

### <a name="Control-Points"></a>Control Points

*   [ULCN1994.zip](files/ULCN1994.zip) - the [1994 ULCN](http://the-moon.us/wiki/ULCN#ULCN_1994), a list of small features with accurately known longitudes, latitudes, and elevations, mostly on the Moon's nearside -- essential for the accurate calibration of nearside images _(28 KB; rev. 27 Sep 2006)_
*   [ULCN2005.zip](files/ULCN2005.zip) - [ULCN 2005](http://the-moon.us/wiki/ULCN#ULCN_2005), a similar list covering the entire Moon but meaningful only in connection with the specific Clementine frames on which they were measured. Most efficiently used in conjunction with the [Clementine-ULCN2005 Point Lister](Clementine-ULCN2005%20Point%20Lister). _(3871 KB; rev. 17 Jan 2007)_
*   [1994 ULCN Supplement v2.csv](files/1994%20ULCN%20Supplement%20v2.csv) - This is the complete 1994 ULCN (as above) supplemented with 103 craters near the Moon's south pole whose longitudes, latitudes, and diameters were measured on the USGS-prepared ULCN2005 [Warped Clementine Basemap](http://webgis.wr.usgs.gov/pigwad/down/moon_warp_clementine_750nm_basemap.htm) ([superceded by Clementine Basemap v2](https://webgis.wr.usgs.gov/pigwad/down/moon_clementine_750nm_basemapV2.htm), and additional features near the Moon's north and south poles read from the preliminary Kaguya Laser Altimeter [topographic maps](http://www.sciencemag.org/cgi/content/abstract/323/5916/897) of the poles published in _Science_ magazine, Feb. 13, 2009\. This was initially prepared in connection with the [LCROSS Dec 2008 Campaign](LCROSS%20Dec%202008%20Campaign) and includes all craters that have been announced as containing possible LCROSS impact targets. Without these, the supplemental points, these regions lack a sufficient density of control points for accurate registration of Earth-based images. In most cases, the new control points have been assigned arbitrary numbers, even though some of them are IAU-named craters. _(73 kb; rev. 2 Mar 2009)_

<a name="Topography"></a>  

### <a name="Topography-Elevations"></a>Topography/Elevations

*   [Clementine_Altimeter_Data.zip](files/Clementine_Altimeter_Data.zip) - a file elevation information (radial distances from the Moon's center) at selected points along the Clementine flight path _(767 KB; rev. 3 Nov 2006)_

<a name="LandingSites"></a>  

### <a name="Landing-Site-Related"></a>Landing Site Related

*   [Apollo_Landing_Site_Points.csv](files/Apollo_Landing_Site_Points.csv) - a list of lunar features with the best-determined positions -- from the work of Davies and Colvin. _(4 KB; rev. 7 Jun 2008)_
*   [Manmade_Objects.csv](files/Manmade_Objects.csv) - list of man-made objects that have intentionally (or otherwise) landed on the Moon at known locations. From [Roncoli (2005)](http://ssd.jpl.nasa.gov/?lunar_doc) plus some recent additions (SMART-1, Chandrayaan-1 MIP, [Chang'e-1](Chang%27e-1%20Impact), Kaguya and LCROSS). _(6 KB; rev. 14 Apr 2009) -- updated with [LROC coordinates](http://lroc.sese.asu.edu/news/index.php?/archives/210-LROC-Coordinates-of-Robotic-Spacecraft.html)_

<a name="LROC"></a>  

### <a name="Lunar-Reconnaissance-Orbiter-Camera"></a>Lunar Reconnaissance Orbiter Camera

*   [CxP_Tier1_RegionsOfInterest.csv](files/CxP_Tier1_RegionsOfInterest.csv) - Tier 1 [Regions of Interest](http://the-moon.us/wiki/Cx35) to be photographed with a view towards possible future human exploration _(1 KB; rev. 10 Jan 2010)_
*   [CxP_Tier2_RegionsOfInterest.csv](files/CxP_Tier2_RegionsOfInterest.csv) - Tier 2 [Regions of Interest](http://the-moon.us/wiki/Cx35) to be photographed with a view towards possible future human exploration _(1 KB; rev. 10 Jan 2010)_

*   LRO Narrow Angle Camera [Master Targeting Database](http://ser.sese.asu.edu/LSM/targeting.php) - this is a list of 6494 locations on the Moon selected for their scientific, or other, interest. The zipped folder includes a cleaned-up version of the spreadsheet from the LROC website (in tab-delimited format for access by those without Microsoft Excel), and transcriptions as LTVT dot files with several optional formats. These allow plotting and labeling the items with their LRO Site_Name's (descriptive names), Site_ID's (LRO-2..LRO-6609), or combinations of the two. Once a LRO region of interest has been identified, additional information about why it was included in the database can be found in the "Rationale" field of the spreadsheet. Examples have been uploaded showing small sections of plates from the _[Consolidated Lunar Atlas](Consolidated%20Lunar%20Atlas)_ annotated by [Site_Name](http://ltvt.wikispaces.com/file/detail/LTVT_Image_LROC_MasterList_example_1.JPG), [Site_ID: SiteName](http://ltvt.wikispaces.com/file/detail/LTVT_Image_LROC_MasterList_example_2.JPG) and [SiteName : Site_ID](http://ltvt.wikispaces.com/file/detail/LTVT_Image_LROC_MasterList_example_2.JPG).
    *   [LROC NAC Master Target List.zip](files/LROC%20NAC%20Master%20Target%20List.zip) - _(735 KB; rev. 11 Jan 2010)_

<a name="Domes"></a>  

### <a name="Domes"></a>Domes

_(see the [domes](http://the-moon.us/wiki/domes) page on the-Moon Wiki for the relationships between these lists)_  

*   [Head_and_Gifford_DomeList_1980.csv](files/Head_and_Gifford_DomeList_1980.csv) - catalog of mare domes from [Head and Gifford](http://adsabs.harvard.edu/abs/1980M&P....22..235H) (1980), listing 81 suspected domes detected on satellite imagery, 68 of which are regarded as "certain". _(4 KB; rev. 21 Jun 2008)_
*   [latest_alpo_domelist-LTVT_format.csv](files/latest_alpo_domelist-LTVT_format.csv) - LTVT transcription of ALPO "[Comprehensive catalog](http://www.glrgroup.eu/old/download.htm)" of lunar domes from the Geological Lunar Researches group, dated 2004\. It lists 631 suspected domes. _(54 KB; rev. 21 Jun 2008)_
*   [GLR_Dome_Catalog_2005.csv](files/GLR_Dome_Catalog_2005.csv) - LTVT transcription of collated [catalog](http://www.glrgroup.eu/old/domes/kapralcatalog.htm) of lunar domes by Kapral and Garfinkle, issued by the Geological Lunar Researches group (GLR) in 2005, and also available [here](http://digilander.libero.it/glrgroup/kapralcatalog.pdf), listing 1107 possible domes of which 168 are said to be "verified" _(36 KB; rev. 18 Jan 2007)_
*   [GLR_domes_CLDC_2009Apr27.csv](files/GLR_domes_CLDC_2009Apr27.csv) - LTVT transcription of GLR [Consolidated Lunar Dome Catalog](http://digilander.libero.it/glrgroup/consolidatedlunardomecatalogue.htm) (CLDC) issued by the Geological Lunar Researches group in 2008 and revised on 27 April 2009, consisting of 92 carefully studied domes _(4 KB; rev. 28 Dec 2009)_

<a name="Others"></a>  

### <a name="Others"></a>Others

*   [Gaddis_Pyroclastic_Database.csv](files/Gaddis_Pyroclastic_Database.csv) -- Database of pyroclastic deposits compiled by [Lisa Gaddis](http://astrogeology.usgs.gov/Projects/LunarPyroclasticVolcanism/lunpyroWebDb.html) of the USGS. Coded as Satellite Features with the database ID number functioning as the letter after the parent feature name. Stated areas have been converted to equivalent circular diameter (km). _(8 KB; rev. 8 Jun 2008)_
*   [ChuckWoods_L100.csv](files/ChuckWoods_L100.csv) -- Chuck Wood's [Lunar 100](http://the-moon.us/wiki/Lunar%20100) list of nearside features of special interest. Note: this file is only for plotting dots to indicate their names and diameters; descriptions are not included. _(6 KB; rev. 7 Dec 2008)_
*   [CWM_Basin_List.csv](files/CWM_Basin_List.csv) -- Chuck Wood's [list](http://www2.lpod.org/cwm/DataStuff/Lunar%20Basins.htm) of impact basin positions and principal ring diameters. _(3 KB; rev. 8 Jun 2008)_
*   [CWM_Basin_List-all_rings.csv](files/CWM_Basin_List-all_rings.csv) -- same as the preceding, but including all listed ring diameters. _(6 KB; rev. 4 Aug 2008)_
*   [CWM_Volcano_List.csv](files/CWM_Volcano_List.csv) -- list of lunar volcanoes and their diameters, compiled by Pike and Clow (1981) -- from [Chuck Wood's Moon](http://www2.lpod.org/cwm/DataStuff/volcano-sizes.html). _(3 KB; rev. 8 Jun 2008)_
*   [Rukl_Sheet_Center_Positions.csv](files/Rukl_Sheet_Center_Positions.csv) -- file for plotting numbered dots at the centers of the 76 nearside map zones in Antonín Rükl's _[Atlas of the Moon](http://the-moon.us/wiki/R%C3%BCkl)_. This list was used for preparing a Rükl-based [index map](http://the-moon.us/wiki/Rukl+Index+Map) on _the-Moon Wiki_. See also the related Rükl-zone feature of the [Go To Tool](Go%20To%20Tool). _(3 KB; rev. 7 Dec 2008)_

<a name="IAUPlanetaryNamedFeatures"></a>  

### <a name="IAU-Named-Features-on-Other-Planets"></a>IAU Named Features on Other Planets

LTVT can be used for mapping and studying photos of planetary objects other than the Moon, provided that the longitude and latitude of the Sub-Observer and Sub-Solar points are known (beginning with version 0_21 these can be automatically computed, for the major planets, with the [Compute Geometry](Compute%20Geometry) button).  

*   [Mercury_IAU_Names.csv](files/Mercury_IAU_Names.csv) _(<span style="color: #ff0000;">rev. 31 Dec 2012</span>)_
*   [Venus_IAU_Names.csv](files/Venus_IAU_Names.csv) _(<span style="color: #ff0000;">rev. 18 Dec 2012</span>)_
*   [Mars_IAU_Names.csv](files/Mars_IAU_Names.csv) _(<span style="color: #ff0000;">rev. 18 Dec 2012</span>)_

These files include the name origin information from the [IAU website](http://the-moon.us/wiki/IAU+Planetary+Gazetteer) which can be displayed by LTVT_v0_21 (and later) using the [Additional Information about Nearest Dot](Additional%20Information%20about%20Nearest%20Dot) option in the [Right Click Image Menu](Right%20Click%20Image%20Menu), as well as the IAU feature numbers which can be used internally to link to the full IAU Gazetteer web pages when an internet connection is available. The 28 Dec 2012 versions use the current default control network for each body, and incorporate [nomenclature changes](http://astrogeology.usgs.gov/HotTopics/index.php?/categories/26-Planetary-Nomenclature/P1.html) through 15 Dec 2012.  

### <a name="External-Sources"></a>External Sources

*   Another excellent source of information in LTVT dot file format (external to the present site) is Kurt Fisher's lists of [Apollo Era Depth Measurements](http://members.csolutions.net/fisherka/astronote/plan/craterdepth/CraterDepthsApolloEra.html#LTVTdatafiles) for Smaller Nearside Lunar Craters and Other Features, a downloadable table of 2414 depths and heights in his Tables 4 and 5).

### <a name="For-the-Future"></a>For the Future

Other dot files that could be added by anyone with the time and energy to compile them:  

*   Locations of historic lunar names from the catalogs of such early lunar mappers as Langrenus, Hevelius and Riccioli.
*   Names and locations of features specified in the original IAU nomenclature of [Blagg and Müller](http://the-moon.us/wiki/Blagg%20and%20M%C3%BCller), particularly, the names and locations of the Greek-lettered peaks that no longer appear in the IAU database.
*   Names and locations of features tabulated in the [System of Lunar Craters](http://the-moon.us/wiki/System%20of%20Lunar%20Craters), a catalog that includes thousands of craters smaller than those in the normal IAU nomenclature.

* * *

This page has been edited 58 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Dec 31, 2012 1:48 pm</div>
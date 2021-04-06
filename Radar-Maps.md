## <a name="Radar Maps-Description"></a>Description

Earth-based radar can be used in several modes to map the Moon. They have the advantage that since the signals can originate at higher lunar latitudes than the Sun ever reaches, the radar waves can (when the [librations](https://the-moon.us/wiki/Librations) are favorable) penetrate into, and return information about, areas that are permanently shaded from the Sun.  

Unlike most Earth-based images, the origin of the radar echoes returned from the Moon is determined mathematically based on their delay (= distance) and Doppler shift (= velocity, produced by the Moon's slow wobble due to libration). The data placed in that way are synthesized into photo-like maps in various projections (for example, an overhead polar map can be produced even though the data is obtained from Earth). If only one receiving dish is used, the signals are typically assumed to arise from a spherical, constant radius surface. Two receiving dishes can be used interferometrically to extract information about the heights of the reflection points above or below the reference surface, giving a three-dimensional topographic mapping.  

## <a name="Radar Maps-Cornell-Smithsonian Radar Mosaic"></a>Cornell-Smithsonian Radar Mosaic

A [recent LPOD](https://www2.lpod.org/wiki/July_4,_2009) describes an S-band radar image produced by Cornell/Smithsonian scientists based on data collected in 2005\. The original is said to resolve features as small as 20 m.  

### <a name="Radar Maps-Cornell-Smithsonian Radar Mosaic-Combined Image"></a>Combined Image

Reduced size versions of the image panes were constructed by Chuck Wood and are available on _[the-Moon Wiki](http://the-moon.us/Cornell-Smithsonian_Radar_Mosaic)_. For the benefit of those wishing to explore this image with LTVT, the panes have been combined into a single image at the reduced resolution, and remapped into an orthographic projection (the view that would be seen by a distant observer looking down on the Moon's south pole).  

That combined image has been uploaded to the [LPOD Photo Gallery](http://www2.lpod.org/coppermine/displayimage.php?pos=-4196) and can be seen here (original data courtesy Cornell University/Smithsonian Institution, further processed by Chuck Wood):  

[![external image normal_SPole_20m_radar_mosaic_orthographic_projection.jpg](http://www.lpod.org/coppermine/albums/userpics/normal_SPole_20m_radar_mosaic_orthographic_projection.jpg "external image normal_SPole_20m_radar_mosaic_orthographic_projection.jpg")](http://www.lpod.org/coppermine/albums/userpics/SPole_20m_radar_mosaic_orthographic_projection.jpg) _<-- click for full-sized image_  

It can be downloaded at its intended size of 3541x4365 either by clicking and saving, or by using the "Save target as..." function in _Internet Explorer_ or the "Save link as..." function in _Mozilla Firefox_.  

### <a name="Radar Maps-Cornell-Smithsonian Radar Mosaic-Calibration Data"></a>Calibration Data

The calibration data are available here:  

*   [SPole_radar_mosaic_LTVT_calibration_data.txt](files/SPole_radar_mosaic_LTVT_calibration_data.txt) _(1.6 kb; rev. 14 July 2009)_

The observer location is given as (0°E, 90°S, elevation="-999") telling LTVT has been mapped to an orthographic view as seen by a distant observer from over the Moon's south pole. The calibration points are pixel (1769,3139) = (0°E, 90°S) and pixel (1769,-70) = (0°E, 63.7°S). Note that the calibration data line needs to be edited to reflect the directory in which the image file is actually located (it has been arbitrarily set to "C:\LTVT\" as a placeholder).  

### <a name="Radar Maps-Cornell-Smithsonian Radar Mosaic-Screenshots"></a>Screenshots

Here are some examples comparing the reduced resolution radar mosaic to the [version 2 Clementine basemap](http://webgis.wr.usgs.gov/pigwad/down/moon_clementine_750nm_basemapV2.htm) from [Map-a-Planet](http://the-moon.us/wiki/Map-a-Planet) (in which the [Clementine](http://the-moon.us/wiki/Clementine) features have supposedly been "warped" to their correct selenodetic positions). In each example the identical region is shown with both textures, and dots from the "1994 ULCN Supplement v2.csv" [dot file](dot%20files) have been superimposed to indicate the differences in registration.  

*   _click on the following thumbnails to see full-sized images_

#### <a name="Radar Maps-Cornell-Smithsonian Radar Mosaic-Screenshots-Moretus"></a>**Moretus**

<table class="wiki_table">

<tbody>

<tr>

<td>Radar  
</td>

<td>Clementine  
</td>

</tr>

<tr>

<td>[![external image RadarMosaic_Moretus_LTVT.JPG?size=64](files/external-c2b796a355d9f74c728aa647b81e292dhttp://ltvt.wikispaces.com/file/thumbnail/RadarMosaic_Moretus_LTVT.JPG?size=64 "external image RadarMosaic_Moretus_LTVT.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/RadarMosaic_Moretus_LTVT.JPG)  
</td>

<td>[![external image Clem_Moretus_LTVT.JPG?size=64](files/external-6fefe27b9be2a02759253c92a58a7abfhttp://ltvt.wikispaces.com/file/thumbnail/Clem_Moretus_LTVT.JPG?size=64 "external image Clem_Moretus_LTVT.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Clem_Moretus_LTVT.JPG)  
</td>

</tr>

</tbody>

</table>

The large crater in the upper left is [Moretus](http://the-moon.us/wiki/Moretus). Note that the 1994 ULCN control points (indicated by red dots) are similarly displaced from the centers of the intended features in both images. This means either that the radar mappers and the Clementine mosaic producers agree the 1994 ULCN points are at slightly the wrong locations, or that the radar mappers have registered their image to the warped Clementine mosaic. Despite this general agreement, if the two images are superimposed, small differences in registration can be observed, mostly in the left-right direction. This might be due to the height differences of the features affecting the observed Doppler shifts, and hence causing a slight mis-assignment of the radar reflections to longitudes.  

#### <a name="Radar Maps-Cornell-Smithsonian Radar Mosaic-Screenshots-Cabeus"></a>**Cabeus**

<table class="wiki_table">

<tbody>

<tr>

<td>Radar  
</td>

<td>Clementine  
</td>

</tr>

<tr>

<td>[![external image RadarMosaic_Cabeus_LTVT.JPG?size=64](files/external-2a75892f6a0c0d8779486173c3ed951dhttp://ltvt.wikispaces.com/file/thumbnail/RadarMosaic_Cabeus_LTVT.JPG?size=64 "external image RadarMosaic_Cabeus_LTVT.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/RadarMosaic_Cabeus_LTVT.JPG)  
</td>

<td>[![external image Clem_Cabeus_LTVT.JPG?size=64](files/external-b6acc25624a33dd9450955870361b6e1http://ltvt.wikispaces.com/file/thumbnail/Clem_Cabeus_LTVT.JPG?size=64 "external image Clem_Cabeus_LTVT.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Clem_Cabeus_LTVT.JPG)  
</td>

</tr>

</tbody>

</table>

To the left of [Cabeus](http://the-moon.us/wiki/Cabeus) is a large double crater, the upper part of which is [Cabeus B](http://the-moon.us/wiki/file/detail/Rukl_73_satellites_SW.jpg). Note that the solar illumination of the Clementine basemap brings out a ridge along the right-hand edge of the lower crater which might not have been expected from the radar data alone.  

#### <a name="Radar Maps-Cornell-Smithsonian Radar Mosaic-Screenshots-Faustini"></a>**Faustini**

<table class="wiki_table">

<tbody>

<tr>

<td>Radar  
</td>

<td>Clementine  
</td>

</tr>

<tr>

<td>[![external image RadarMosaic_Faustini_LTVT.JPG?size=64](files/external-a4dc2fea25ac74ea443f9f2c73be3420http://ltvt.wikispaces.com/file/thumbnail/RadarMosaic_Faustini_LTVT.JPG?size=64 "external image RadarMosaic_Faustini_LTVT.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/RadarMosaic_Faustini_LTVT.JPG)  
</td>

<td>[![external image Clem_Faustini_LTVT.JPG?size=64](files/external-a7bb308e4c79935cd6878ffcb0e62a79http://ltvt.wikispaces.com/file/thumbnail/Clem_Faustini_LTVT.JPG?size=64 "external image Clem_Faustini_LTVT.JPG?size=64")](http://ltvt.wikispaces.com/file/detail/Clem_Faustini_LTVT.JPG)  
</td>

</tr>

</tbody>

</table>

Large portions of the interiors of [Haworth](http://the-moon.us/wiki/Haworth), [Shoemaker](http://the-moon.us/wiki/Shoemaker) and [Faustini](http://the-moon.us/wiki/Faustini) are visible to the radar. Those same areas are in shadow when the Sun is used as the source of illumination, as in the Clementine mosaic.  

* * *

This page has been edited 2 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Jul 14, 2009 7:36 pm</div>
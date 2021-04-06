
## <a name="Utility Programs-Description"></a>Description

A collection of supplementary programs of assistance to users of LTVT. Each program is distributed in a zip-compressed folder that contains the program executable as well as further directions and usually the Pascal source code. Simply unzip the folder and double-click on the executable file to run the program. The files can be kept in the original folder or can be placed in any other folder. Most will work most easily if they are placed in the same folder with the LTVT executable.  
<a name="Calibration_Data_Lister"></a>  

## <a name="Utility Programs-Calibration Data Lister"></a>[Calibration Data Lister](Calibration%20Data%20Lister)

This program reads a file of LTVT image calibration data, and extracts all lines containing a particular character pattern. A new pattern can be substituted for the found one. A typical usage is to locate all calibrations related to images in a particular folder, and to create a new list in which images of the same name will be stored in a different folder.  

*   [Calibration_Data_Lister.zip](files/Calibration_Data_Lister.zip) _(226 kb; <span style="color: #ff0000;">rev. 03 Mar 2010</span> -- can now handle data files with comments after file name)_

<a name="Clementine-ULCN2005_Point_Lister"></a>  

## <a name="Utility Programs-Clementine-ULCN2005 Point Lister"></a>[Clementine-ULCN2005 Point Lister](Clementine-ULCN2005%20Point%20Lister)

The purpose of this program is to permit automated calibration of the individual 750 nm Clementine tiles that were used by the USGS for producing their so-called ULCN 2005 -- a set of lunar control points at specific pixel positions on those images whose selenodetic longitudes and latitudes are supposed to be accurately known. Given a control point name, this program can list all the 750 nm frames on which the point was measured; and alternatively, given a Clementine frame number, it can prepare a custom LTVT dot-file listing all the ULCN 2005 control points that were measured on it (together with their x-y positions on the frames.  

*   [Clementine_ULCN2005_Point_Lister.zip](files/Clementine_ULCN2005_Point_Lister.zip) _(225 kb; rev. 17 Jun 2008)_

<a name="Crater_Shadows_Simulator"></a>  

## <a name="Utility Programs-Crater Shadows Simulator"></a>[Crater Shadows Simulator](Crater%20Shadows%20Simulator)

This program predicts and displays the shadow pattern expected when a circular crater with a cylindrically symmetric profile is illuminated at a specified sun angle. It can also read and plot crater depth profiles recorded to disk file by LTVT.  

*   [Crater Shadows Simulator.zip](files/Crater%20Shadows%20Simulator.zip) _(253 kb; v1.2 rev. 12 Nov 2008)_

<a name="IAU_Names_Checker"></a>  

## <a name="Utility Programs-IAU Names Checker"></a>[IAU Names Checker](IAU%20Names%20Checker)

This program can be used at any time to verify that the names in an LTVT [dot file](dot%20files) are consistent with the current feature names in the [IAU Planetary Gazetteer](http://the-moon.us/wiki/IAU%20Planetary%20Gazetteer). Any discrepancies will be noted, and new files will be created from which a corrected dot file can be easily constructed.  

*   [IAU_Names_Checker.zip](files/IAU_Names_Checker.zip) _(267 kb; <span style="color: #ff0000;">rev. 28 Mar 2011</span> -- this version works with the new [.TSV downloads](http://planetarynames.wr.usgs.gov/AdvancedSearch))_

<a name="Image_Grabber"></a>  

## <a name="Utility Programs-Image Grabber"></a>[Image Grabber](Image%20Grabber)

A versatile program for retrieving images from the internet and storing local copies on the user's hard drive, based either on a user-supplied list of URL's or on a specified numeric sequence of file names. Can also operate from a user-supplied LTVT cal file, searching the URL list for matching names, retrieving the images and creating a new cal file pointing to the directory to which the images were downloaded. Version 1.4 and later download the requested files in a separate "thread" making the program more responsive while downloads are in progress. Version 1.5 and later display the error code if there seems to be a problem with the download. Version 1.7 and later are capable of reading input lists in which the URL and LTVT calibration data are merged in a single file. Version 1.8 is capable of handling file names containing commas, and can process cal files with comments added after the file names.  

*   [Image_Grabber.zip](files/Image_Grabber.zip) _(v1.8.2; 275 kb; <span style="color: #ff0000;">rev. 03 Feb 2012</span>)_ -- includes directions, source code and executable

<a name="LTO_Retriever"></a>  

## <a name="Utility Programs-LTO Retriever"></a>LTO Retriever

An older program for retrieving map products from the LPI Map Catalog. Requires saving the index page to disk, and depends very much on the structure of the resulting file. Its functions have largely been replaced by the LTVT _Image Grabber_.  

*   [LTO_Retrieval.zip](files/LTO_Retrieval.zip) _(223 kb; rev. 9 Jun 2008)_ -- includes directions and executable

<a name="Spacecraft Angles"></a>  

## <a name="Utility Programs-Spacecraft Angles"></a>[Spacecraft Angles](Spacecraft%20Angles)

Solves for the the spacecraft position (needed for calibrating [satellite photos](Satellite%20Photo%20Calibration%20Window)) when only the image center point and camera pointing angles are known.  

*   [Spacecraft_Angles.zip](files/Spacecraft_Angles.zip) _(240 kb; rev. 20 Jun 2008)_ -- includes directions and executable

<a name="WAC_Viewer"></a>  

## <a name="Utility Programs-LROC WAC Previewer"></a>LROC WAC Previewer

Allows for a rough mosaicing of EDR format [LROC](http://the-moon.us/wiki/LRO) Wide Angle Camera PDS [data files](http://lroc.sese.asu.edu/data/LRO-L-LROC-2-EDR-V1.0/) (consisting of a time sequence of spectrally-filtered surface images displaced by spacecraft drift) into 8-bit BMP format image files that can be opened with LTVT. The additional required support data for these (date, time, spacecraft location, pointing and corner coordinates) can be found by putting the file name (which should end in **E.IMG, but should be entered without the .IMG extension) as Product ID in the LROC [Image Search](http://wms.lroc.asu.edu/lroc/search) engine. Before assembling, the user specifies whether the framelets need to be inverted (as happens when the spacecraft is in its "+X" orbital configuration) and also the amount of spacecraft drift between exposures (using about 11 pixels vertically, 0 pixels horizontally). See [Anderson, 2009](http://adsabs.harvard.edu//abs/2009LPI....40.1905A) for a quick explanation of the "pushframe" format (which, aside from the difference in framelet shape, is much the same as an amateur would obtain taking a sequence of images as the Moon drifts through a fixed telescope's field of view). The present utility program implements a quick-and-dirty (the results are not geometrically perfect) method of mosaicing the individual framelets inspired by two recent [LPOD's](https://www2.lpod.org/wiki/September_1,_2010).  

*   [LROC_WAC_Previewer.zip](files/LROC_WAC_Previewer.zip) _(v1.6.1; 280 kb; <span style="color: #ff0000;">updated 19 Sep 2010</span>)_ -- includes directions, executable and source code

_Note:_ As can be seen from the corner coordinates given in the support data, many of the assembled WAC images are mirror-reversed compared to normal ("naked eye") lunar views. To load such images directly into LTVT, the 03 Sep 2010 [development version](LTVT%20Download#DevelopmentVersion) or later of LTVT is needed, because the mirroring code for calibrated satellite images was inadvertently ignored in earlier versions. Alternatively, the saved .BMP images can be flipped left-right with any photo processing software (transforming then to "normal" non-mirrored views), and then calibrated, substituting left for right when reading the support data. Also note that calibrations based on the corner coordinates (and probably all calibrations of WAC images prepared in this way) are imprecise due to the changing viewpoint and geometric distortion at the edges of the field.  

Versions 1.5 and beyond of the WAC Previewer are capable of generating automatic (but very crude) calibration data for loading into LTVT. To use this feature one has to download one of the INDEX files for the LROC EDR data from the PDS archive. These appear in the INDEX directories of the EDR [release folders](http://lroc.sese.asu.edu/data/LRO-L-LROC-2-EDR-V1.0/) (double-click the release folder of interest -- they are numbered sequentially -- then double click on the INDEX folder found within it), which are posted every three months. They are tab-delimited text files. As explained in INDXINFO.TXT, the one labeled INDEX.TAB has support data just for the EDR files in that release. The one labeled CUMINDEX.TAB is a concatenation of the support data for the current EDR release and all prior releases.  

Version 1.6 offers an option to attempt to correct the geometric distortion according to the algorithm of [Robinson (2010)](http://adsabs.harvard.edu/abs/2010SSRv..150...81R), however the corrections achieved are imperfect. Additional study will be required to determine if the pixels are actually being moved by the recommended results, and (if the results are not quite right) if other distortion constants would work better. Although there are no input boxes for them, the distortion-correction parameters can be altered by copying the provided "_WAC_Previwer.ini_" text file to the program folder and editing the values it contains with a text processor (such as _Notepad_ or _WordPad_). See the instructions for details (The 14 Sep 2010 update corrects an error in the zipped file, where _WAC_Previwer.ini_ was inadvertently placed in the _Source code_ subfolder, rather than the main program folder where it belongs. Those with earlier downloads can simply move it by hand, perhaps keeping a copy with the original parameters in the Source folder for reference.).  

Version 1.6.1 has improved directions for viewing "calibrated" stacks in LTVT.  

John Moore has posted on [the-Moon Wiki](http://the-moon.us/wiki/Assembling_WAC_Images) a series of screenshots showing how to use the WAC Previewer to prepare an image of a specific feature.  

<a name="PDS_IMG_Reader"></a>  

## <a name="Utility Programs-PDS IMG Reader"></a>PDS IMG Reader

Allows exploration of most monochrome IMG format images on NASA's Planetary Data System (PDS) nodes.  

*   [PDS_IMG_reader.zip](files/PDS_IMG_reader.zip) _(v2.1.1; 325 kb; <span style="color: #ff0000;">rev. 16 Sep 2010, minor correction 17 Sep 2010</span>)_ -- includes directions, executable and screenshot

Once the correct data encoding has been deciphered, the image data can be saved in Windows BMP grayscale format (256 levels of gray) or as a tab-delimited ASCII text file. This utility was used to produce the global topography maps provided on under [Additional Textures](Additional%20Textures). Version 1.4 can also read and convert to BMP or text individual bands from the Band-Interleaved-by-Line data produced by the Chandrayaan-1 [Moon Mineralogy Mapper (M3)](http://the-moon.us/wiki/Chandrayaan-1). Version 1.5 has a _Preview_ button to visualize what the processed data will look in grayscale as well as a _Reset_ button to automatically determine the number of image lines based on the file size. The latter is helpful for the many data sets in which a series of files of differing sizes shares all the same data parameters other than length. Version 2.1 rearranges the user interface and adds support for files in which there is padding embedded among the "real" data.  

*   _Note: In its current incarnations, the PDS IMG Reader takes a very long time to complete the Histogram and file conversion operations. This is because it opens the disk file and retrieves the contents of each image cell individually. Once the functionality and interface have been finalized it could be made much faster by reading and processing whole lines of disk data at a time._

* * *

This page has been edited 59 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Feb 3, 2012 3:23 pm</div>

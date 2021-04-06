## <a name="The Consolidated Lunar Atlas-Description"></a>Description

The _[Consolidated Lunar Atlas](https://the-moon.us/wiki/Consolidated_Lunar_Atlas)_ (CLA) is book of Earth-based photographs of the Moon's nearside, taken at moderate resolution and at a variety of lighting angles. Although not quite up the quality of the best modern amateur images, it still provides a useful overview. This page explains how to view and analyze the CLA "plates" with LTVT.  

## <a name="The Consolidated Lunar Atlas-Procedure"></a>Procedure

Using the provided calibration data and list of URL's pointing to the locations of the original images on the web, it should be easy for users to assemble a set of calibrated and searchable CLA images on their own hard drive.  

1.  Download and unzip the Calibration Data (below) and read the further directions it contains.
2.  Download the URL List (below).
3.  The URL List can be used by the [LTVT Image Grabber](Image%20Grabber) utility to place local copies of each referenced image in any desired folder on your hard drive.
4.  Alternatively the [LTVT Image Grabber](Image%20Grabber) can use both the Calibration Data File and the URL list to download just those images for which calibration data can be found, and automatically generate a new calibration file pointing to the location of the downloaded copies on the local hard drive.
5.  Either way, a number of the CLA plates are in *.TIF format, and thse need to be converted to *.JPG or *.BMP format in order to make them readable by LTVT. Follow the directions in the Calibration Data zipped file.
6.  If necessary, manually edit _CLA_calibrations.txt_ so the image paths and file names match the actual paths and file names you have selected. If you choose the same image format as that specified in the Calibration Data file, then this should not be necessary if you use the second _[Image Grabber](Image%20Grabber%20-%20Cal%20Data%20Mode)_ option.
7.  Either select _CLA_calibrations.txt_ -- or the modified on created by the _Image Grabber_ -- as the current LTVT Calibrated Photos file (under _Files...Change external file associations..._) or use any text processor to paste the new CLA calibration into the current Calibrated Photos file.
8.  The CLA images should now be accessible in LTVT (from _Files...Load a calibrated photo_ or by clicking the _Find Photos_ button at the bottom right corner of the Main Window (with the region of interest centered in the viewing window).

## <a name="The Consolidated Lunar Atlas-Calibration Data"></a>Calibration Data

Each image in the URL list was registered to the 1994 ULCN (see _Shortcomings_ below), resulting in the following LTVT calibrations:  

*   [Consolidated_Lunar_Atlas_Calibration_Data.zip](files/Consolidated_Lunar_Atlas_Calibration_Data.zip) _(13 kb; rev. 5 Jun 2008)_

The zipped file includes the calibrations (a text file in *.csv format) and further instructions:  

*   CLA_calibrations_Explanation.txt : _further details_
*   CLA_calibrations.txt : _the actual calibration data_

CLA_calibrations.txt specifies that the images are in *.JPG format and stored in a folder called "C:\CLA". You may need to edit these if you use the manual download option or choose a .BMP image format.  

## <a name="The Consolidated Lunar Atlas-URL List"></a>URL List

The following list gives the web address of each image included in the calibration. It can be used in conjunction with the [Image Grabber](Image%20Grabber) to automatically download local copies to the user's hard drive.  

*   [ConsolidatedLunarAtlas_URL_list.txt](files/ConsolidatedLunarAtlas_URL_list.txt) _(16 kb; rev. 5 Jun 2008)_

## <a name="The Consolidated Lunar Atlas-Additional Image"></a>Additional Image

The image of the Full Moon provided with the on-line version of the CLA is extremely compressed in the vertical direction. This version has been stretched to make it approximately circular. A calibration of this supplementary frame is included in the Calibration Data file, and its URL on the Wiki is included in the URL list.  

*   Y842-stretched.jpg _(1 Jun 2007, 427 kb)_ : [Y842-stretched.jpg"](files/Y842-stretched.jpg)

## <a name="The Consolidated Lunar Atlas-Shortcomings"></a>Shortcomings

The on-line versions of the CLA plates have moderate to large amounts of geometric distortion, possibly due to their having been photographed with a tipped camera: the image geometry does not precisely match that expected for the Moon at the stated dates and times. As a result, the LTVT calibrations provided here are very imperfect , as can be seen by overlaying the 1994 ULCN control points: some areas are reasonably well registered, others are not. It is impossible to obtain a perfect registration over the whole field.  

* * *

This page has been edited 7 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Aug 12, 2009 10:45 am</div>
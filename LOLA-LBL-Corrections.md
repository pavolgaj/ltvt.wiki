[Examples](Examples)... [Digital topography](Digital%20topography)... [Sources of Planetary DEM Data](Sources%20of%20Planetary%20DEM%20Data)...  

* * *
## Table of Contents

* [Description](#description)
* [Details](#details)

## <a name="description"></a>Description

In the early releases of [LDEM_4.LBL](http://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/LDEM_4.LBL) and [LDEM_16.LBL](http://imbrium.mit.edu/DATA/LOLA_GDR/CYLINDRICAL/IMG/LDEM_16.LBL), the "OFFSET" of the raw data values was incorrectly listed as "1728216." (meters). This was corrected to "1737400." on 22 Mar 2010\. However the new *.LBL files contain new errors making the LOLA *.IMG files unreadable by releases of LTVT prior to 23 Mar 2010, and causing the polar stereographic DEM's to display with an incorrect scale. New *.LBL files were uploaded twice on 25 Mar 2010, the second appearing close to correct, however containing a change in MAP_SCALE units not anticipated by LTVT.  

## <a name="details"></a>Details

**Correcting scale of LOLA [polar stereographic](Sources%20of%20Planetary%20DEM%20Data#LOLA_polar_DEMS) *.LBL files dated 22 Mar 2010:**  

1.  Open the *.LBL file with a text editor, such as Notepad or WordPad
2.  Find the line towards the end of the file the line "MAP_SCALE = 100 <m>"
3.  Change the number from "100" to the correct scale (as indicated in the earlier descriptive text), which can vary from 20 to 400 (meters).
4.  Also look for the line that says "CENTER_LATITUDE". The number should be either "90 <deg>" for north polar projections, or "-90 <deg>" for south polar projections. If the "-" sign for south polar projections has been omitted, it needs to be inserted.
5.  Save the file and exit the text editor.

**Making LOLA *.LBL files dated 22 Mar 2010: readable by earlier versions of LTVT**  
_(this manual editing is not necessary for LTVT_v0_21_3x.exe released 23 Mar 2010 or later)_  

1.  Open the *.LBL file with a text editor, such as Notepad or WordPad
2.  Find the line under "OBJECT = UNCOMPRESSED_FILE" saying something like _FILE_NAME = "LDEM_64.IMG"_.
3.  Change the word _FILE_NAME_ to _^IMAGE_.
4.  In the _polar_ DEM's, find the line "LINE_SAMPLES" (under "OBJECT = IMAGE). Correct the "LINE_SAMPLES" number so that it equals the one listed on the "LINES" line preceding the "LINE_SAMPLES" line _(do not make this correction to the simple cylindrical global DEM's)_. Also correct the "MAP_SCALE" of the polar DEM's as described above.
5.  Save the file and exit the text editor.

**Making polar LOLA *.LBL files dated 25 Mar 2010: readable by earlier versions of LTVT**  
_(this manual editing is not necessary for LTVT_v0_21_3x.exe released 25 Mar 2010 or later)_  

1.  Open the *.LBL file with a text editor, such as Notepad or WordPad
2.  Find the line towards the end of the file the line "MAP_SCALE = nnn <m/pixel>" where "nnn" is a number.
3.  Change <m/pixel> to <m>.
4.  Save the file and exit the text editor.

* * *

This page has been edited 3 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Sep 20, 2010 2:17 pm</div>
[How to](How%20to)..  

* * *

## Table of Contents

* [Description](#description)
* [Internationalization Problems](#internationalization-problems)


## <a name="description"></a>Description

Many of the files used by LTVT are in what is called "[comma separated value](http://en.wikipedia.org/wiki/Comma-separated_values)" (CSV) format. These are simple text files consisting of lines of items separated by commas (,). Such files are typically assigned a extension of ***.csv**, and double-clicking on one with this extension will generally open it (by default) with a spreadsheet program, such as Microsoft Excel. _**It is strongly recommended that all but the most experienced LTVT users open and edit these files only with a simple text processor, such as Notepad or Wordpad. To do this, right-click on the file icon and use the Open with... option.**_  

## <a name="internationalization-problems"></a>Internationalization Problems

*   A major problem with the CSV format is that in many parts of the world the comma symbol is used to represent the decimal point, and in those countries a semi-colon (;) is used as the item separator in *.csv files.
*   Because of this, files saved by a spreadsheet program in *.csv format under one system of internationalization _may not_ open correctly on a computer set to a different system of internationalization.
*   If for some reason it is necessary to edit an LTVT *.csv file with a spreadsheet program (for example to sort, or otherwise rearrange items) it is strong recommended that the Control Panel be used to temporarily set the International Settings to **English (US)**. If this setting is _not_ used, Excel may be unable to recognize the ',' (comma) separator and unable to interpret the periods (.) used for decimal points in the US. Conversely, if a list is saved in "*.CSV" with any other internationalization, it is quite possible the commas will be converted to semi-colons, corrupting the file.
*   Most operations, such as substituting one image containing folder name for another in an LTVT calibration data file, can be accomplished with a **text processor**. Doing so will avoid the internationalization problem.

* * *

This page has been edited 4 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Jun 17, 2008 12:25 pm</div>
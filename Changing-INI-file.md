[LTVT function details](LTVT%20function%20details).. [Main Screen](Main%20Screen).. [Files Menu](Files%20Menu)..  

* * *

## <a name="Changing the *.ini file-Description"></a>Description

Windows *.INI files are used for saving to disk the default values of many LTVT options (dot and color preferences, file associations, etc.). The *.INI file can be changed using the **_Change *.ini file..._** dialog in the Files menu in the upper right of the main screen.  

## <a name="Changing the *.ini file-Details"></a>Details

New in LTVT_v0_21, this menu item invokes a standard Windows file-opening dialog. When the new *.ini file has been selected, the values stored in it will be read from disk and overwrite the current options. That file will also be used for storing options to disk whenever one of the _Save as defaults_ buttons in an LTVT window or the [Save all options...](Saving%20Options) menu item in the main screen is clicked.  

![Change_ini_dialog.gif](files/Change_ini_dialog.gif "Change_ini_dialog.gif")  

The Change *.ini file... dialog makes it easy to switch between versions of LTVT with different preferred settings, for example default [map style](Dot%20Preferences) and [orientation](Cartographic%20Options), or with [texture files](texture%20files) and [DEM choices](DEM%20Options) appropriate for different [planets](Selecting%20Target%20Planet).  

## <a name="Changing the *.ini file-The Start-up *.ini File"></a>The Start-up *.ini File

LTVT _always_ reads the file _LTVT.ini_ on start-up, so you should save to that file (if not present, automatically created, even if empty, each time LTVT starts) your "default default" settings. Erasing _LTVT.ini_ will cause LTVT to start with the "factory pre-sets", which may or may not be suitable for your installation.  

* * *

This page has been edited 4 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Mar 6, 2010 5:35 pm</div>
# <a name="Running Scripts"></a>Running Scripts

## <a name="Running Scripts-Description"></a>Description

Scripts allow you to automate LTVT operations. They can be run using the **_Run script..._** dialog in the Files menu in the upper right of the main screen.  

*   _Note: This menu item is available only in LTVT_v0_21_5x and beyond_

## <a name="Running Scripts-Details"></a>Details

New in LTVT_v0_21_5, this menu item produces a window in which scripts can be entered and run.  

![ScriptDialog.gif](files/ScriptDialog.gif "ScriptDialog.gif")  

*   Script commands are entered in the upper memo box, one command per line.
    *   For details of the permissible command syntax see:
        *   [LTVT_Script_Syntax.txt](files/LTVT_Script_Syntax.txt) _(7 KB; <span style="color: #ff0000;">rev. 8 November 2010</span>)_
        *   Note: to view this text file with the intended word-wrap, it may be necessary to download it to disk and then open the saved copy, turning word-wrap on in the View options.
*   Clicking _Run_ starts execution with the first command.
*   Clicking _Pause_ halts execution after completion of the currently-executing command.

## <a name="Running Scripts-Example"></a>Example

*   Here is an animation produced with the following script which asks LTVT to generate the "Texture 1" image for each day from November 1 to November 27, 2010, and save them to disk as "1.bmp", "2.bmp", .. "27.bmp":

    *   [Libration script.txt](files/Libration%20script.txt)

    *   The [Main Screen](Main%20Screen) controls were set with Time at 00:00 UT, the Location = Geocentric and the Texture 1 file used was the LOLA grayscale DEM with a red dot placed at the Moon's mean center (0ºE/0ºN), and the "Mark center" option was selected.
    *   The images were then loaded into ImageJ with the "File...Import...Image sequence..." command, which resulted in the following animation:
        *   [![external image 2010Nov_Libration_Animation.gif?size=64](files/external-712fd5c8396f698ba12fbeb5a95dd1d9http://ltvt.wikispaces.com/file/thumbnail/2010Nov_Libration_Animation.gif?size=64 "external image 2010Nov_Libration_Animation.gif?size=64")](http://ltvt.wikispaces.com/file/detail/2010Nov_Libration_Animation.gif) <-- click to view
    *   It shows the Moon's nominal center point (the red dot) revolving around the sub-observer point. Unfortunately when saved as a GIF animation Image J did not preserve the original red color for the dot in all frames.

<a name="PlatoSunrise"></a>  

*   Here is another example: an animation of sunrise over [Plato](http://the-moon.us/wiki/Plato) produced by incrementing the sub-solar longitude in steps of 0.5°
    *   Earth-based view (click to see full size, also available in an [overhead view](http://ltvt.wikispaces.com/file/detail/PlatoSunrise_Aerial_Animation.gif)):
        *   [![external image 188263763?size=32](files/external-6ae145b0c4684bbc5745320af4a07010http://ltvt.wikispaces.com/file/thumbnail/PlatoSunrise_Earth-based_Animation.gif/188263763?size=32 "external image 188263763?size=32")](http://ltvt.wikispaces.com/file/detail/PlatoSunrise_Earth-based_Animation.gif)
    *   This is the script used to produce the two animations:
        *   [Plato_Sunrise_Script.txt](files/Plato_Sunrise_Script.txt)
    *   After adjusting the display and simulation parameters as desired, the script redraws the simulation with each specified sub-solar longitude and saves the sequentially numbered results to disk. The sub-solar latitude and the geometry of the Earth-based view were set to match those at the time of the famous observation of a ["hooked" shadow](http://ltvt.wikispaces.com/Digital+Topography#PlatoLastLight) on the floor of Plato, as seen by [Wilkins and Moore](http://the-moon.us/wiki/Wilkins%20and%20Moore) using the great Paris Meudon refractor, assuming it was made 1952 Apr 3 at 19:30 UT.

* * *

This page has been edited 6 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Dec 15, 2010 12:44 pm</div>
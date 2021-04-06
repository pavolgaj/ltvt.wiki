[LTVT function details](LTVT%20function%20details).. [Main Screen](Main%20Screen).. [Tools Menu](Tools%20Menu)..  

* * *

## <a name="Libration Tabulator-Description"></a>Description

This window, accessible from the [Tools Menu](Tools%20Menu) on the [Main Screen](Main%20Screen) permits one to plan when features near the Moon's limb will be visible.  

## <a name="Libration Tabulator-Details"></a>Details

When the Libration Tabulator is running, the following window will be visible:  

![Libration_Tabulator-annotated.GIF](files/Libration_Tabulator-annotated.GIF "Libration_Tabulator-annotated.GIF")  

*   **1** : In this section one specifies the position of the feature of interest (which can be anywhere on the Moon), and the range of acceptable [sun angles](http://the-moon.us/wiki/Sun_Angle) (in general, the sun angle has to near or above zero for a feature to be visible).
*   **2** : Here one specifies the observing constraints: how high the Moon must be above the observer's horizon; how high the Sun is allowed to be (generally, this will be a value below zero), and how far the target feature can be from the Moon's apparent center (a distance of 89.75° is at the theoretical limb of a smooth Moon, and anything larger than that will be beyond the theoretical limb).
*   **3** : The observer's location is automatically copied from the Main Screen, but can be modified here.
*   **4** : The range of dates to be explored is specified here. LTVT re-evaluates the librations and observing geometry at intervals specified by the Search Step. A small search step will give more precise results, but require more computation.
*   **5** : Clicking the Tabulate key starts the computations. If the "Show All" box is checked, every computation will be listed: that is, there will be a line for each time separated by the Search Step. If "List Start/End" is checked (as in the example), the first and last moments of each interval in which all constraints are met will be listed, as well as the moment when the requested feature is at its mimimum distance from the Moon's center (if not equal to the start or end time).
*   **6** : The results appear here. Unless the "Show All" box has been checked in **5**, one line will be printed for each "window" in which all the requested constraints are met. The time listed will be the one at which the target feature has its smallest distance from disk center ("maximum libration") during that window.
*   **7** : Click the "Abort" button to terminate a run prematurely. Clicking "Clear" erases the contents of area **6**, and the "Font" button permits one to change the type face.

For examples of the Libration Tabulator output, and how to read it, see [this message](http://groups.google.com/group/lcross_observation/msg/8b3a9afc34b99932) on the LCROSS Observations Group: [example 1](http://lcross_observation.googlegroups.com/attach/8b3a9afc34b99932/LibrationTabulator_2009ObservingOps_unrestricted.txt?gda=B409_0YAAAB5p-eSlrG9YDqmeSPGGQxEDQCESFaGdRRCmgf4Q1aJKkPd8ToaXqwFCvNo1AYeUkxx40jamwa1UURqDcgHarKEE-Ea7GxYMt0t6nY0uV5FIQ&view=1&part=2) [example 2](http://lcross_observation.googlegroups.com/attach/8b3a9afc34b99932/LibrationTabulator_2009ObservingOps_with_LCROSS_ViewingRestrictions.txt?gda=V0MLwkYAAAB5p-eSlrG9YDqmeSPGGQxEDQCESFaGdRRCmgf4Q1aJKssnqKmCcbx-zELO6fR3sQpx40jamwa1UURqDcgHarKEE-Ea7GxYMt0t6nY0uV5FIQ&view=1&part=3). These examples show how the Libration Tabulator can be used to locate dates on which a feature of interest can be seen both in sunlight and onto the visible disk. In the second example, the additional constraints that the Moon be at least 45° above the horizon and the Sun at least 30° below the horizon are imposed. For more detailed information about conditions on a given night, one would re-run the Libration Tabulator for that limited range of hours with some suitable interval (say, once every 15 minutes) using the "Show All" mode: [example 3](http://lcross_observation.googlegroups.com/attach/dd8f018033e6a361/LibrationTabulator_Nansen_F_May_1to6_2009.txt?gda=ZyRLaEYAAABglvh9jMBjnSkuXaXJzcBULr9r-XDx0_ovc4mPOKz-suVvPavZTIbcqlr1s0nwIq5x40jamwa1UURqDcgHarKEE-Ea7GxYMt0t6nY0uV5FIQ&view=1&part=2).  

* * *

This page has been edited 9 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Mar 6, 2009 4:45 pm</div>
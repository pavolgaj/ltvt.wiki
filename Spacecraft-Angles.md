[Downloads](Downloads).. [Utility Programs](Utility%20Programs)..  

* * *
## Table of Contents

* [Description](#Description)</div>
* [Operation](#Operation)</div>
   * [Solving for Spacecraft Position](#Solving-for-Spacecraft-Position)</div>
   * [Solving for the Principal Point](#Solving-for-the-Principal-Point)</div>

## <a name="Description"></a>Description

The most basic information needed to interpret a satellite photo of the Moon is the location of the camera, expressed in terms of the selenographic longitude and latitude over which it is located (the so-called spacecraft "nadir point"), and its radial distance from the Moon's center. That information, together with the date and time and the coordinates of the lunar feature at the center of the field (the so-called photograph "principal point"), is required as input by LTVT. If it is a photo of a previously imaged area, the coordinates of the principal point and the rotational angle of the image can be inferred from the features portrayed, but the spacecraft position is difficult to infer.  

Unfortunately, the known spacecraft location is often suppressed in favor of supplying quantities derived from it, such as the tilt (relative to a line pointed towards the spacecraft nadir) of the camera axis, and its azimuth relative to a line pointing towards the Moon's north pole. Sometimes the slant distance from the camera to the target point is also given.  

This program has two modes of operation. Both modes require knowledge of the camera pointing direction. In one mode the spacecraft position (needed by LTVT) is inferred from the surface feature at which the camera is pointed. In the other, the principal point coordinates are calculated from the spacecraft position.  

All calculations assume a 1737.4 km radius spherical Moon.  

## <a name="Operation"></a>Operation

### <a name="Solving-for-Spacecraft-Position"></a>Solving for Spacecraft Position

![Spacecraft_Camera_Angles-annotated_1.JPG](files/Spacecraft_Camera_Angles-annotated_1.JPG "Spacecraft_Camera_Angles-annotated_1.JPG")  

1.  The available data for the camera's tilt (relative to a line towards the Moon's center), the clock angle of that direction relative to line towards the Moon's north pole, and the spacecraft's elevation above the Moon's surface are entered in Section 1.
2.  The coordinates of the principal point (the selenographic coordinates of the feature at the center of the image) are entered in Section 2.
3.  Clicking the **_Solve_** button (at "3") causes the answer to appear in the boxes above. As a further check (since the answer is approximated by iteration), the exact principal point that is expected with the specified pointing from this spacecraft position is displayed below.

### <a name="Solving-for-the-Principal-Point"></a>Solving for the Principal Point

![Spacecraft_Camera_Angles-annotated_2.JPG](files/Spacecraft_Camera_Angles-annotated_2.JPG "Spacecraft_Camera_Angles-annotated_2.JPG")  

1.  The available data for the camera's tilt (relative to a line towards the Moon's center), the clock angle of that direction relative to line towards the Moon's north pole, and the spacecraft's elevation above the Moon's surface are entered in Section 1.
2.  The known spacecraft location is entered in Section 2.
3.  Clicking the **_Compute_** button at "3" displays the computed principal point coordinates in the boxes above.

* * *

This page has been edited 1 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Jun 20, 2008 4:55 pm</div>
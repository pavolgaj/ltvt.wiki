[LTVT function details](LTVT%20function%20details).. [Main Screen](Main%20Screen).. [Files Menu](Files%20Menu).. 


## <a name="User Photo Calibration Window-Description"></a>Description 

This window permits the user to "calibrate" Earth-based images for loading and analysis with LTVT. The basic idea of the calibration is simple: features at known longitudes and latitudes should form a definite pattern in the sky as seen from a particular location on Earth at a particular time. The actual pattern seen in a photo should differ from this theoretical pattern only in the way it is rotated and scaled. Identifying any two points of known longitude and latitude is sufficient to determine how the image is rotated and scaled, and hence to determine the expected positions of all other features in the photo. 

## <a name="User Photo Calibration Window-Details"></a>Details 
The procedure for calibrating an Earth-based photo is illustrated by the following example using a photo of the Moon's north polar region by Naples (Italy) amateur Achille Giordano. 
![UserPhotoCalibator-annotated.JPG](files/UserPhotoCalibator-annotated.JPG "UserPhotoCalibator-annotated.JPG") 

* 1\. The first step is to locate the image to be calibrated using the **Open** dialog. 

* 2\. The **Zoom** controls allow one to increase or decrease the size of the image. Decreasing the size is sometimes necessary to see the whole photo at once, although the size of the display window can also be increased by dragging the lower left corner. 

* 3\. **Step 1**: Knowing the date, time and observer location is essential to obtaining an accurate calibration. This information can be **Copied** from the [Main Screen](Main%20Screen), or it can be entered manually. Although only rarely used, it is possible to enter a value of "-999" for the user site elevation. This a special code which LTVT understands to mean that the image being calibrated is an orthographic (distant) view looking directly down on the _**lunar**_ longitude and latitude specified in the preceding boxes. This is used, for example, for calibrating Earth-based maps which typically represent the Moon as seen from over (0,0). This should not be used for images taken from spacecraft, which show the Moon as seen from close range. There is [separate form](Satellite%20Photo%20Calibration%20Window) for calibrating them. It should also not be used for maps in non-orthographic projections, such as Mercator or Lambert. Again there is a [separate form](LTO%20Chart%20Loader) for loading these. 

* 4\. **Step 2**: As explained above, it is necessary to identify the pixel locations of two points of known selenographic longitude and latitude. For precise calibrations, points from the [1994 Unified Lunar Control Network](Dot%20Files) are normally used by changing the [File Associations](File%20Associations%20Menu) in the Main Screen. These points can be overlain on a similar image in that window and when a control point that can be recognized in the photo to be calibrated has been found, the mouse [right click menu](Right%20click%20image%20menu) can be use to [copy the nearest dot](Copying%20nearest%20dot%20to%20reference%20point) to the reference point. This data is, in turn, copied into the present form using the **Copy from Main Screen Button**. Having done this, the corresponding point in the image to be calibrated is indicated by clicking the mouse on it. A red plus mark will be drawn at that point, and its pixel location will be copied into the data entry boxes. One has thus assigned lunar coordinates to a definite pixel position. The correspondence can also be entered manually if someone has supplied the information in advance. In the example, the point at **4'** has been clicked on. This is the point called "M1101" in the 1994 ULCN. 

* 5\. **Step 3**: The preceding procedure is repeated for a second point, which is represented by a blue plus mark. All subsequent measurements in LTVT will be based on the expected distance and bearing between these two points. For this reason, the two points used should be as widely spaced as possible -- ideally in opposite corners of the photo. This gives the most accurate estimate of scale and orientation. In the example, the point at **5'** has been clicked on. This is "Kane G" in the 1994 ULCN. 

* 6\. **Step 4**: This step gives the user a chance to verify that an accurate calibration has been achieved. This is accomplished by moving the mouse over the calibrated image and noting the mouse coorinates that are displayed above the image. Pointing the mouse at any third point that can be recognized in the Main Screen should give coordinates similar to those displayed there. Some lunar images are **[mirror-reversed](Cartographic%20Options)**, and (when appropriate) it is essential to check this box to get an accurate result. 

* 7\. When everything is in order, click the **Save** button to store the result to the calibrated data [disk file](File%20Associations%20Menu), initially called _PhotoCalibrationData.txt_. * Photos that have been calibrated can be subsequently loaded into LTVT with the [Calibrated Photo Selection](Calibrated%20Photo%20Selection) menu. 

## <a name="User Photo Calibration Window-Additional Information"></a>Additional Information 

* The present incarnation of LTVT regards the Moon as a perfect sphere with all features at the same height with respect to the center. As on Earth, actual surface features vary in height, and this affects their expected positions as seen in projection. Their projected positions can also be distorted by atmospheric refraction. Since LTVT neglects both these effects, the calibrations are slightly imperfect; but the errors are generally small except very close to the limb. 

* If errors are made, the calibrated data [disk file](File%20Associations%20Menu) can be edited with any plain text processor. Since the file is intended primarily for reading by machine, the lines are rather long, and not easy to read. Editing should probably be limited to deleting erroneous lines, or commenting them out by putting a "*" (asterisk) in the first column. 

* * * 

This page has been edited 4 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Nov 6, 2017 1:24 pm</div>
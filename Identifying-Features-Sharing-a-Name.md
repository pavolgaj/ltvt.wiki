[LTVT function details](LTVT%20function%20details).. [Main Screen](Main%20Screen).. [Right click image menu](Right%20click%20image%20menu)..  

* * *

## Table of Contents

* [Description](#description)
* [Details](#details)


## <a name="description"></a>Description

This function is intended to identify all features in the displayed field of view that share the same root name.  

## <a name="details"></a>Details

The following example illustrates the result obtained click in the vicinity of [Alphonsus](http://the-moon.us/wiki/Alphonsus) (the background image is from the _Consolidated Lunar Atlas_):  

![IdentifySharedNameFeatures_example.JPG](files/IdentifySharedNameFeatures_example.JPG "IdentifySharedNameFeatures_example.JPG")  

The features labeled with single letters are "satellite features" named after Alphonsus (for example, "Alphonsus A" and so on).  

The present logic of this function works correctly only for the Moon, where when a Latin feature type descriptor is part of the name, it always appears at the start. For features other than craters, landing site features and albedo markings (which have no descriptive part), LTVT defines the "root" as everything following the first term. But on planets other than the Moon, the descriptor is equally likely to come before or after the feature-specific name. In such cases, LTVT will identify and label all features with exactly the same descriptor.  

* * *

This page has been edited 3 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Mar 6, 2010 4:47 pm</div>
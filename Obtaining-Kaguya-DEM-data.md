[Examples](Examples-of-Using-LTVT)..[Digital topography](Digital%20topography)...  

* * *


## Table of Contents

* [Description](#description)
* [Kaguya DEMs](#kaguya-DEMs)

## <a name="description"></a>Description

This page explains how to obtain the _Digital Elevation Model_ (DEM) files required for [simulating](Digital%20topography) the Moon's appearance.  

## <a name="kaguya-DEMs"></a>Kaguya DEMs

### UPDATE Oct 10, 2018:  
Some links in the information below do not work.  Until we have a chance to find out the new locations of the data, these can help you get what you're looking for:

[SELENE Data Archive](https://darts.isas.jaxa.jp/planet/pdap/selene/)

[SELENE Data File Index](https://darts.isas.jaxa.jp/pub/pds3/)
 
[KAGUYA (SELENE) Product Format Description - Laser Altimeter (LALT) -](https://darts.isas.jaxa.jp/pub/pds3/sln-l-lalt-5-topo-ggt-map-v2.0/document/LALT_Format_en_V01.pdf)

[SELENE Image Gallery](http://www.kaguya.jaxa.jp/gallery/index_e.html)

***

DEM's of the full lunar disk at a resolution of 1 point per degree, and of the regions within 5° of each pole at 64 points per degree, have been available in ASCII format (human readable lists of longitude, latitude and elevation) from a [Kaguya Image Gallery](http://wms.selene.jaxa.jp/selene_viewer/en/observation_mission/lalt/lalt_005.html) page since February 10, 2009\. Although the polar DEM's are quite useful, the 1° sampling interval of the global DEM is not really adequate for rendering any but the grossest details of the lunar disk.  

As long promised, the full global DEM at 16 points per degree resolution was released on November 2, 2009\. It (and new versions of the polar DEMs extended to 10° from the poles) can be obtained from the [SELENE Data Archive](https://www.soac.selene.isas.jaxa.jp/archive/index.html.en). These files are mostly in a machine readable ("PDS") format, and unfortunately the interface for obtaining them is less than intuitive.  

The DEM files which LTVT can read (and the _only_ ones it can currently read) are:  

<table class="wiki_table">

<tbody>

<tr>

<td>Description  
</td>

<td>File name  
</td>

<td>Size  
</td>

</tr>

<tr>

<td>LALT/Higher Level/Global Grid Topographic MAP of the Moon  
</td>

<td>
LALT_GGT_MAP.IMG  
</td>

<td>63.31 MB  
</td>

</tr>

<tr>

<td>LALT/Higher Level/Topographic Image of the Lunar North Pole  
</td>

<td>
LALT_GT_NP_IMG.IMG
</td>

<td>56.28 MB  
</td>

</tr>

<tr>

<td>LALT/Higher Level/Topographic Image of the Lunar South Pole  
</td>

<td>
LALT_GT_SP_IMG.IMG
</td>

<td>56.28 MB  
</td>

</tr>

</tbody>

</table>


These are contained within files of the same name, but with a ".sl2" extension, which have to be downloaded and unzipped, as explained below.  

### UPDATE Oct 10, 2018:  The steps below might not be necessary.  Here are direct links to the above files: 

[LALT_GGT_MAP.IMG](https://darts.isas.jaxa.jp/pub/pds3/sln-l-lalt-5-topo-ggt-map-v2.0/data/LALT_GGT_MAP.IMG) taken from index [folder](https://darts.isas.jaxa.jp/pub/pds3/sln-l-lalt-5-topo-ggt-map-v2.0/)

[LALT_GT_NP_IMG.IMG](https://darts.isas.jaxa.jp/pub/pds3/sln-l-lalt-5-topo-gt-np-img-v2.0/data/LALT_GT_NP_IMG.IMG) taken from index [folder](https://darts.isas.jaxa.jp/pub/pds3/sln-l-lalt-5-topo-gt-np-img-v2.0/) 

[LALT_GT_SP_IMG.IMG](https://darts.isas.jaxa.jp/pub/pds3/sln-l-lalt-5-topo-gt-sp-img-v2.0/data/LALT_GT_SP_IMG.IMG) taken from index [folder](https://darts.isas.jaxa.jp/pub/pds3/sln-l-lalt-5-topo-gt-sp-img-v2.0/)


***

The steps required are as follows:  

1.  Click the _Create Account_ link, and establish a user name. This seems to be necessary because the data are delivered by a link supplied via e-mail, and it does not appear possible to get the link to the data without an account (and hence an e-mail on file).
2.  Click _Data Search_ and enter your user name (_case sensitive_) and password.
3.  You should now see the **Data Search** screen.
4.  Click _Product Selection_. This should open a separate **Product Selection** window.
5.  On the left, in the drop-down box, click _LALT (Laser ALTimeter)_. The display in the box should change to "Higher Level Standard" with the words _LALT (Laser ALTimeter)_ now appearing below the box next to an orange _Add_ arrow.
6.  Click the _Add_ or _Add All_ arrow. A list of all LALT-related products will appear in the **Determination List** box on the right. You can highlight individual items and click _Product Explanation_ to get an idea of what they are about.
7.  Click the _Determination_ button. This will return to the **Data Search** page with all the LALT-related items listed in the **Product** box.
8.  At the bottom of the **Data Search** page, click the _Search Execution_ button. You should see a new page entitled **List of Search Result**, with the LALT-related items listed in a drop-down box at the top of the page. As you highlight various items, they will listed on a separate line towards the bottom of the page, telling you the file name and size. Clicking on the file name link in that line will describe the item in some detail.
9.  When you see an item you want listed on the bottom line, check the box in the "Order" column at the end of the line, and then click the orange _add cart_ shopping cart icon below that. You should see a message "It added to the order list.". Click OK.
10.  Repeat this for each item you want.
11.  Review the items you have selected by clicking the orange _order list_ button. Again, the items are listed one at a time via a drop-down box at the top of the **Order List** page, but the number of files and the total size of the requested download will be listed in blue under that. Again, you have an opportunity to click on the file names when displayed on the line at the bottom of the page, and to delete any inadvertently-selected items.
12.  When you are happy with the **Order List**, click close and you should be returned to the **List of Search Result** page. Click the _Confirm Order Contents_ button at the bottom of that page.
13.  You should now see a **Confirm Order** page listing all the items and the e-mail address to which the download link will be sent. Finally, click the _Order Completion_ button at the bottom of that page.
14.  You can review past orders using the _Order Status_ link at the top the **SELENE Data Archive** page. A status of "Progress" means the order is being worked on. A status of "Success" means the download link has been sent to your e-mail address.
15.  Check your e-mail for a "Preparation Completed" message from "_SOAC_operator@jaxa.jp_" containing a link to the FTP site from which the requested items can be downloaded.

Notes:  

1.  If you sign in as a _Guest_ you can go through all the steps described above, but will have to complete the registration form (supplying an e-mail address) before the order can be placed. In this case, the button at the bottom of the **List of Search Result** page will read _User Registering and Order is Placed_ instead of _Confirm Order Contents_.
2.  As explained in the e-mail you will receive, the files obtained from the FTP site have a "*.sl2" extension, which you may need to change to "*.tar" for use on Windows PC's. The extension means that several files have been concatenated together. You will need to use a decompression software, such as [7-Zip](http://www.7-zip.org/download.html) to extract the *.IMG file that you requested. For those unfamiliar with it, 7-Zip, when installed, adds options to the Windows right-click menu. The easiest way to extract the uncompressed files is to right-click on the "*.sl2" file(s) and select "Extract here...". Although 7-Zip seems to recognize the ".sl2" extension directly, some Windows unzipping software will be unable to recognize these files unless you manually change the extension to "*.tar".
3.  The DEMs are also available in human-readable ASCII table format, with file names like "LALT_GGT_NUM.TAB". These are the same data but about eight times larger to download. The MAP/Image formats are more compact and can be read more easily by a computer.
4.  Files listing the exact coordinates and results of individual altimeter measurements are also available (as opposed to the data smoothed and interpolated to the grid that is described above). These are called "Time Series" and are similar to the [Clementine Altimeter](Dot%20files#Topography) data, but LTVT cannot directly read them.
5.  Gray-scale versions of the global and polar gridded DEM's are available on the [Additional Textures](Additional%20Textures) page. These make a nice compliment to the DEM data, and help to visualize where the high and low points are located. They can be used in place of any one of LTVT's normal three [texture files](texture%20files).

* * *

This page has been edited 12 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Dec 2, 2009 9:32 am</div>
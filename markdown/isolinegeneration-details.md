#### Isolines {#t367303 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \>
Isolines.**

The **Isolines** command analyzes a grid **Source layer** of continuous
data, and returns a linear feature class of major and minor isolines. An
isoline is a line or curve on a surface that connects points of equal
data value. Major isolines indicate major divisions of Z or data value,
while minor isolines indicate the subdivisions. The two types of
isolines are usually distinguished visually with major isolines shown
with a greater line width than the minor isolines. A contour map is a
common example of an isoline map, with each contour connecting points of
equal elevation.

By default, the **Isolines** command creates a feature class with the
following two attributes.

+-----------------------+-----------------------+-----------------------+
| Attribute             | Value                 | Type                  |
+-----------------------+-----------------------+-----------------------+
| IsolineValue          | The Z or data value   | Double                |
|                       | associated with the   |                       |
|                       | isoline feature.      |                       |
+-----------------------+-----------------------+-----------------------+
| Major                 | -1 = major isoline\   | Short Integer         |
|                       | 0  = minor isoline    |                       |
+-----------------------+-----------------------+-----------------------+

However, additional attributes can be generated if the **Generate
classification attributes** options is specified.  This option will
additionally create the following two attributes:

+-----------------------+-----------------------+-----------------------+
| Attribute             | Value                 | Type                  |
+-----------------------+-----------------------+-----------------------+
| Classification        | 0 = Standard\         | Short Integer         |
|                       | 1 = Hidden            |                       |
|                       | Depression\           |                       |
|                       | 2 = Depression\       |                       |
|                       | 4 = Deepest           |                       |
|                       | Depression\           |                       |
|                       | 8 = Hilltop\          |                       |
|                       | 9 = Unknown           |                       |
+-----------------------+-----------------------+-----------------------+
| Closed                | True = Closed\        | Boolean               |
|                       | False = Open          |                       |
+-----------------------+-----------------------+-----------------------+

The attribution process is applied to the entire input layer and takes
place after the isolines are generated.  Therefore, defining the
[Minimum
area](isolinegeneration-details.htm#o371655 "Minimum Area"){#h371656
.jumptemplate target="_self"} option is an important consideration (that
is, if the minimum area is not defined, all insignificant isolines will
be used in the attribution process).  Also, spatial filters will not
affect the attribution process; therefore, if the user has defined
spatial filters, it is recommended that they be turned off before
assessing the results of the attribution process.

A map of isolines is called an isopleth map. Isopleth maps are used to
generalize and simplify maps of continuous data. Contour maps, in which
the isolines are lines of constant elevation, are probably the most
common example of isopleth maps. Other examples are isopleth maps
showing pollutant concentration, mineral deposition, rock unit
thickness, gravitational acceleration, atmospheric pressure, air or
water temperature, crime incident frequency, salinity, or
evapotranspiration.

The **Isolines** command is often applied to physical data, such as
elevation data (in the form of a DEM), cumulative rainfall, barometric
pressure, crop yields, wind velocity, or pollutant concentration. It can
also give meaningful results when applied to statistical data, such as
incident rates or population densities. The **Isolines** command can be
applied to any grid layer of continuous data that can be reasonably
thought of as representing a surface.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} In order to successfully process
large data sets, you can allocate more memory to the application and
less memory to the operating system by adding a /3GB switch to the
*boot.ini* file as follows.  (This procedure applies to the Windows XP
operating system only.)

1.  Click **Start \> Run**.

2.  On the **Run** dialog box, type **notepad c:\\boot.ini**.

3.  Click **OK**.

4.  Add a **/3GB** switch to the end of the **\[operating systems\]**
    section of the *boot.ini* file, as shown in the following example:

    ![](o367947.png){#f367947 .hgdalloutputslinkedgeomediatemplate
    height="151" width="512" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  Click **File \> Save**.

6.  Restart the computer.

### Inputs {#inputs .heading3}

The **Isolines** command takes a **Source layer** of continuous data.
**Source layers** may contain either
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} data values. The higher the precision of
the data the smoother the isolines will be. The higher the cell
resolution of the data the more accurately placed the isolines will be.

When the available data is either non-continuous or incomplete, use one
of the [interpolation](glossary.htm#o368996 "Interpolation"){#h370360
.jumptemplate target="_self"} commands to create a continuous surface
layer to use as input for **Isolines**.
**[Spline](spline-details.htm "Spline"){#h367454 .jumptemplate
target="_self"}** is recommended for point data, and
[IDW](idw-details.htm "IDW"){#h367452 .jumptemplate target="_self"} for
contour or incomplete data.

To improve the \"smoothness\" of isolines made from continuous integer
data, use the [Calculator](calculator-details.htm "Calculator"){#h367433
.jumptemplate target="_self"} to Float the values then run the
**[Smooth](smooth-details.htm "Smooth"){#h367546 .jumptemplate
target="_self"}** command with either **Mean** or **Median** smoothing
prior to contouring. The greater the range of values, the better the
contours will be. Keep in mind that smoothing will alter the original
data values, lowering local peaks and raising local low points.

### Results {#results .heading3}

The **Isolines** command produces a feature class of isoline polylines
and a thematic legend entry of major and minor isolines. The \"Major\"
attribute is used to create the thematic legend entry, with polylines
with the attribute equal to -1 (Majors) styled with a thicker line, and
polylines with the attribute equal to 0 (Minors) styled with thinner
lines.  The command optionally produces a feature class of isoline
labels.

### Details {#details .heading3}

The **Isolines** dialog box displays information about the **Source
layer** that can be used to select input values for the command
parameters. This information includes: **Min. Z value** (the minimum
data or Z-value in the layer), **Max. Z value** (the maximum data or
Z-value in the layer), **Number of zones** (the number of distinct data
values in the layer), **Data type** (fixed point or floating point), **Z
units** (the units of measurement associated with the data values of the
layer), **Resolution** (the magnitude and units of the grid cell
resolution).

Two tabs, the Generation tab and the Labeling tab, provide controls for
specifying parameters for line smoothing and line generalization, and
for selecting options for labeling the generated lines.

#### Generation tab {#generation-tab .heading4}

The **Start value** and **End value** parameters define the range of
values for which isolines will be computed. The **Start value** and
**End value** parameters can be specified to include all values of the
**Source layer**, or only a subset of those values. Default values are
approximated based upon the Min and Max Z values.

The minimum possible value for an isoline is the **Start value**, or,
when the **Start value** is less than the minimum **Source layer**
value, the **Start value** plus a multiple of the **Resulting interval
value**. For example, if the minimum data value for the **Source layer**
is 132, and the **Start value** and **Result interval value** are,
respectively, 100 and 10, then the first possible value for an isoline
is 140 (140 = 100 + 4x10), and subsequent possible isoline values are
150, 160, 170, etc.

**Major interval value** and **Minors between majors** defines the size
of the major isoline interval and the number of minor, or subintervals,
between each major interval. These two parameters together are used to
compute and display the **Result interval value**, which is the value
difference between sequential isolines, whether major or minor.

[]{#o371655}

##### Minimum Area {#t371655 .heading5}

The **Minimum area** parameter defines the minimum area for which an
enclosing isoline will be computed. This parameter is used to eliminate
anomalous features, that might appear as small pits or peaks, from the
resulting Feature class.

The **Line generalizing** and **Line smoothing** parameters are used to
produce more efficient, smoother isolines. An isoline is considered
\"more efficient\" when it is composed of fewer vertices and segments.
The **Isoline** command employs the Lang Simplification Algorithm
(http://www.sli.unimelb.edu.au/gisweb/LGmodule/LGLangVisualisation.htm).

**Line generalizing** examines isolines, looking for vertices that are
either colinear, or \"close enough\" to be considered colinear. These
vertices do not add useful information, and are removed. The process
does not move points, nor does it add them. The **Line generalizing**
process takes two parameters: **Line generalizing**, which defines how
many vertices to consider at a time, and **Line generalizing distance**,
which is the maximum distance that can be considered \"close enough\" to
be considered colinear.

The **Line generalizing** process is iterative **point reduction**. For
a given vertex, or focal point, the algorithm constructs a straight line
between the focal point and the nth vertex from that point, where \"n\"
is the value of the **Line generalizing distance** parameter. The
distance between the line and each intermediate vertex is computed. Any
vertex that is less than \"m\" from the line (where \"m\" is the value
of the **Line generalizing** parameter, measured in grid cells) is
considered \"close enough\" to be considered colinear, and is removed.
If all intermediate points are removed, then the former nth vertex
becomes the new focal point, and the process is repeated for that point.
Otherwise, a straight line is constructed between the focal point and
the (n-1)th vertex, the distance between the line and each intermediate
vertex is computed, and the \"close enough\" vertices are removed. This
process continues until either all intermediate vertices are removed, or
the line is being drawn between the focal point and the vertex
immediately after it. If this occurs, the vertex following the focal
point becomes the new focal point.

The default **Line generalizing** parameter is 0 and the default **Line
generalizing distance** value is 0.5. **Line generalizing** will reduce
the number of vertices on some or most isolines, which will speed up the
drawing of the isoline on the screen and reduce the storage requirements
of the isoline feature class. If **Line generalizing** is 0, the **Line
generalizing distance** parameter is ignored.

The **Line smoothing** process does not add or remove vertices, but
moves them closer to a smoothing window average. The degree of smoothing
is dependent on the size of the smoothing window, the radius of which is
given by the **Line smoothing** parameter. The **Isoline** command
employs the McMaster Slide Averaging Algorithm
([http://www.motiondraw.com/md/as_samples/t/LineGeneralization/demo.html](http://www.motiondraw.com/md/as_samples/t/LineGeneralization/demo.html){.jumptemplate
target="_self"}).

The **Line smoothing** algorithm computes the positional average of a
focal point and the n vertices on either side of it, where \"n\" is the
Line smoothing parameter. The focal point is then moved to a position
halfway between its original location, and the location of the window
average. This process is repeated for each isoline vertex, always using
the original (non-moved) positions of the vertices to compute the
averages.

The default **Line smoothing** parameter is 2. **Line smoothing** is
generally used to \"clean up\" jagged or blocky isolines that can result
from poor data quality or integer data. Smoothing is particularly useful
for flat areas. Use smoothing values between 0 and 3. Higher values will
move the isolines too far from known elevations.

The **Generate classification attributes** check box is used to enable
or disable the additional attribute generation processes.  If this check
box is unchecked (the default), the command will generate only the
**IsolineValue** and **Major** attributes.  If this check box is
checked, the command will generate the **Classification** and **Closed**
attributes.  The following tables describe the **Classification** and
**Closed** attribute values.

+-----------------------------------+----------------------------------------------------+
| Classification Values             | Description                                        |
+-----------------------------------+----------------------------------------------------+
| **Standard**\                     | A contour that cannot be classified using one of   |
| (Value = 0)                       | the other definitions described below.  Also, a    |
|                                   | contour that is open.                              |
+-----------------------------------+----------------------------------------------------+
| **Depression**\                   | A closed contour that is not the inner-most        |
| (Value = 2)                       | contour but is a contour that is completely        |
|                                   | contained by higher elevation contours.  In the    |
|                                   | example provided below, there are two depression   |
|                                   | contours (highlighted using thick red lines).      |
|                                   |  These depression contours have a value of 212.5   |
|                                   | and they are completely contained by a closed      |
|                                   | contour with a value of 225.                       |
|                                   |                                                    |
|                                   | ![light_bulb_icon](light_bulb_icon.png){#f769381_1 |
|                                   | .sgialloutputslinkedimaginetemplate height="40"    |
|                                   | width="40" vspace="0" hspace="0" align="bottom"    |
|                                   | border="0"} The outer containing contour is        |
|                                   | closed; however, because of the zoom level, this   |
|                                   | cannot be seen.                                    |
|                                   |                                                    |
|                                   | ![](o367951.png){#f367951                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="231"  |
|                                   | width="551" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
+-----------------------------------+----------------------------------------------------+
| **Deepest Depression**\           | An inner-most contour (i.e. a contour that         |
| (Value = 4)                       | contains no other contours) that is completely     |
|                                   | contained by higher elevation contours.  In the    |
|                                   | example below, there is one deepest depression     |
|                                   | contour (highlighted using thick red lines).  This |
|                                   | deepest depression contour has a value of 200 and  |
|                                   | this contour is completely contained by a contour  |
|                                   | with a value of 212.5.                             |
|                                   |                                                    |
|                                   | ![](o367952.png){#f367952                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="213"  |
|                                   | width="538" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
|                                   |                                                    |
|                                   | There are exceptions to this case.  For example,   |
|                                   | deepest depression contours of the same value or   |
|                                   | different values can also be adjacent to one       |
|                                   | another as long as they are completely contained   |
|                                   | by contours of a greater value.  in the example    |
|                                   | provided below, there are two deepest depression   |
|                                   | contours (highlighted using thick red lines) of    |
|                                   | the same value (200) and they are completely       |
|                                   | contained by a contour with a greater value        |
|                                   | (212.5).                                           |
|                                   |                                                    |
|                                   | ![](o367953.png){#f367953                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="212"  |
|                                   | width="550" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
+-----------------------------------+----------------------------------------------------+
| **Hilltop**\                      | An inner-most closed contour (i.e. a contour that  |
| (Value = 8)                       | contains no other contours) that is completely     |
|                                   | surrounded or contained by lower elevation         |
|                                   | contours (highlighted using thick red lines).  In  |
|                                   | the example provided below, there are two hilltop  |
|                                   | contours, each of which are closed and contained   |
|                                   | by lower elevation contours that are closed.       |
|                                   |                                                    |
|                                   | Specifically, the smaller hilltop contour (to the  |
|                                   | north) has a contour value of 350, and this        |
|                                   | contour is completely contained by a contour with  |
|                                   | a vlaue of 337.5 and the larger hilltop contour    |
|                                   | (to the south) has a contour value of 362.5, and   |
|                                   | this contour is completely contained by a contour  |
|                                   | with a value of 350.                               |
|                                   |                                                    |
|                                   | ![](o367955.png){#f367955                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="247"  |
|                                   | width="542" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
|                                   |                                                    |
|                                   | There are exceptions to this case. For example,    |
|                                   | hilltop contours of the same value or different    |
|                                   | values can also be adjacent to one another, as     |
|                                   | long as they are completely contained by contours  |
|                                   | of a lesser value.                                 |
|                                   |                                                    |
|                                   | For example, below is a case where two hilltop     |
|                                   | contours (highlighted using thick red lines) of    |
|                                   | the same value (425) are completely contained by a |
|                                   | contour with a lesser value (412.5).               |
|                                   |                                                    |
|                                   | ![](o367956.png){#f367956                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="349"  |
|                                   | width="456" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
|                                   |                                                    |
|                                   | If the **Profile** command is used to draw a line  |
|                                   | across the DEM that was used to generate these     |
|                                   | contours, the hilltop classification clearly       |
|                                   | depicts the presence of two hilltops.              |
|                                   |                                                    |
|                                   | ![](o367957.png){#f367957                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="498"  |
|                                   | width="457" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
+-----------------------------------+----------------------------------------------------+
| **Unknown**\                      | This classification is used to depict closed       |
| (Value = 9)                       | contours that could fall into either the           |
|                                   | **Depression** or **Hilltop** categories (i.e.     |
|                                   | contours that could not be resolved given their    |
|                                   | location and context to other contours).           |
|                                   |                                                    |
|                                   | In the example provided below, there are two       |
|                                   | contours with a designation of **Unknown**         |
|                                   | (highlighted using thick red lines). These         |
|                                   | **Unknown** contours have an elevation value of    |
|                                   | 387.5 and are surrounded by two open contours.     |
|                                   | These open contours do not have the same elevation |
|                                   | value.                                             |
|                                   |                                                    |
|                                   | The larger contour has an elevation value of 375,  |
|                                   | while the smaller contour to the south (on the     |
|                                   | edge of the map) has an elevation value of 387.5   |
|                                   | and, because of this specific condition, the       |
|                                   | contours contained within them could be classified |
|                                   | as either a **Hilltop** or a **Depression**.       |
|                                   |                                                    |
|                                   | ![light_bulb_icon](light_bulb_icon.png){#f769381_2 |
|                                   | .sgialloutputslinkedimaginetemplate height="40"    |
|                                   | width="40" vspace="0" hspace="0" align="bottom"    |
|                                   | border="0"} If the second smaller contour to the   |
|                                   | south had an elevation value of 375, then the two  |
|                                   | **Unknown** contours in question would be          |
|                                   | completely surrounded or contained by lower        |
|                                   | elevation contours, and therefore would have been  |
|                                   | classified as **Hilltops**.                        |
|                                   |                                                    |
|                                   | ![](o367958.png){#f367958                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="483"  |
|                                   | width="521" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
+-----------------------------------+----------------------------------------------------+
| **Unknown (formerly Hidden        | ![light_bulb_icon](light_bulb_icon.png){#f769381_3 |
| Depression, Value = 1 )**\        | .sgialloutputslinkedimaginetemplate height="40"    |
| (Value = 9)                       | width="40" vspace="0" hspace="0" align="bottom"    |
|                                   | border="0"} All contours previously classified as  |
|                                   | \"**Hidden Depression**\" are now simply           |
|                                   | classified as \"**Unknown**\" since both are       |
|                                   | surrounded by open contours that obfuscate the     |
|                                   | nature of the contour. The only distinction        |
|                                   | previously was whether the surrounding contours    |
|                                   | were equal or higher in elevation versus equal or  |
|                                   | lower in elevation.                                |
|                                   |                                                    |
|                                   | A closed contour that is surrounded by open        |
|                                   | contours or has closed neighbors that have an      |
|                                   | equal or greater value.  In the example provided   |
|                                   | below, there are many depression contours          |
|                                   | (highlighted using thick red lines); however, each |
|                                   | of these closed contours is surrounded by open     |
|                                   | contours or has a neighbor of equal or greater     |
|                                   | value.                                             |
|                                   |                                                    |
|                                   | ![](o367948.png){#f367948                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="205"  |
|                                   | width="517" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
|                                   |                                                    |
|                                   | In the example provided below, there are four      |
|                                   | depressions (highlighted using thick red lines)    |
|                                   | containing a value of 175, 187.5, 187.5, and 175   |
|                                   | (left to right respectively).  In this particular  |
|                                   | instance, the depressions are contained by two     |
|                                   | open contours of equal value and greater value.    |
|                                   |                                                    |
|                                   | ![](o367949.png){#f367949                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="214"  |
|                                   | width="551" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
|                                   |                                                    |
|                                   | In this last example, there are two depressions    |
|                                   | (highlighted using thick red lines) containing a   |
|                                   | value of 175.  In this case, the depressions are   |
|                                   | contained by multiple open contours of equal       |
|                                   | value.                                             |
|                                   |                                                    |
|                                   | ![](o367950.png){#f367950                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="204"  |
|                                   | width="524" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
+-----------------------------------+----------------------------------------------------+

+-----------------------------------+--------------------------------------+
| Closed Values                     | Description                          |
+-----------------------------------+--------------------------------------+
| False                             | An open contour is a contour line    |
|                                   | that has a different start and end   |
|                                   | point (i.e. these points do not      |
|                                   | match spatially).  In the example    |
|                                   | below, the **Isolines** command was  |
|                                   | used to generate contours.  The      |
|                                   | resulting feature class was mapped   |
|                                   | thematically by the Closed attribute |
|                                   | to illustrate the resulting          |
|                                   | classification (i.e. closed contours |
|                                   | are highlighted using thick red      |
|                                   | lines).                              |
|                                   |                                      |
|                                   | ![](o367959.png){#f367959            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="258" width="545" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   | As can be seen from the above        |
|                                   | graphic, the contour lines that do   |
|                                   | not have the same start and end      |
|                                   | points have been classified with a   |
|                                   | value of **False**, and therefore    |
|                                   | these lines represent open contours. |
+-----------------------------------+--------------------------------------+
| True                              | A closed contour is a contour line   |
|                                   | that has a same start and end point  |
|                                   | (i.e. these points match spatially). |
|                                   | In the example provided below, the   |
|                                   | **Isolines** command was used to     |
|                                   | generate contours. The resulting     |
|                                   | feature class was mapped             |
|                                   | thematically by the **Closed**       |
|                                   | attribute to illustrate the          |
|                                   | resulting classification.            |
|                                   |                                      |
|                                   | ![ClosedTrue](o371667.png){#f371667  |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="251" width="532" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   | As can be seen from the above        |
|                                   | graphic, the contour lines that have |
|                                   | the same start and end points have   |
|                                   | been classified with a value of      |
|                                   | **True**, and therefore represent    |
|                                   | closed contours.                     |
+-----------------------------------+--------------------------------------+

The **Place results in map window** check box is used to determine
whether to display the output lines in the active map window.

#### Labeling tab {#labeling-tab .heading4}

**Details**

Selecting this check box will enable the controls in the Details group
box.

**Precision**

Indicates the precision (number of digits after the decimal) of the
isoline labels.  The default value is 1 which means integer with no
digits after the decimal.

**Orientation**

The orientation of the label with respect to the map window.  The
orientations available are:

Top of map

Bottom of map (default)

Left of map

Right of map

**Minimum isoline length**

Specify the minimum length an isoline must be for the isoline to be
labeled.  The units are the same as the **Distance** units specified on
the **Units and Formats** tab of the **GeoWorkspace Coordinate System**
dialog box in GeoMedia Desktop.

**Place one label at isoline mid point**

This option will place one label at the mid point of an isoline.  This
point is calculated as half the distance between the start and end point
of the isoline.

**User specified spacing**

This option calculates the number of labels using the value entered in
the Spacing field.

**Spacing**

Type the distance to put between labels.  The first label will be placed
this distance from the start point of the isoline.  All the labels will
be equally spaced at this distance.  The units are the same as the
**Distance** units specified on the **Units and Formats** tab of the
**GeoWorkspace Coordinate System** dialog box in GeoMedia Desktop.

**Font**

This button invokes the GeoMedia **Select Style** dialog box, where you
can select style properties for the labels, such as font and text size.

**Display frame**

This check box reflects the **Display Frame** setting on the **Style
Properties** dialog box, but allows you to set it without bringing up
the **Style Definition** dialog box.  The value of this check box
(checked or unchecked) will stay synchronized with the value of the
**Display** frame check box on the **Style Properties** dialog box. The
default value is checked.

**Result feature**

Type the name of the output feature class that contains the labels
generated for the selected isoline feature.

**Place results in map window**

Select the check box to display the output labels in the active map
window.

[Isoline - Examples](isoline-examples.htm "Isoline Examples"){#h367962
.jumptemplate target="_self"}

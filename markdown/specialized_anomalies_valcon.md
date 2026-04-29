#### Specialized Anomalies (Connectivity Validation) {#t341765 .heading4}

[![](arrowright.gif){#i343881 .expandicon border="0"}Shared
Edge](javascript:toggleBlock('343881') "Shared Edge"){#h343881
.expandingblocktemplate target="_self"}

::: {#d343881 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | A line or area boundary shares an    |
|                                   | edge (coincident linear geometry)    |
|                                   | with another line or area boundary.  |
|                                   |  An anomaly exists when the edge is  |
|                                   | less than some specified length      |
|                                   | (tolerance).                         |
|                                   |                                      |
|                                   | ![](o342328.png){#f342328            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="349" width="523" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   | In the example above, Line A and     |
|                                   | Area C share edge E1.  The length of |
|                                   | E1 is less than the specified        |
|                                   | tolerance; therefore, it is an       |
|                                   | anomaly.  Line B and Area C share    |
|                                   | edge E2.  The length of E2 is        |
|                                   | greater than the specified           |
|                                   | tolerance; therefore, it is not an   |
|                                   | anomaly.                             |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | None                                 |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The coincident features and the      |
|                                   | linear geometry that is shared       |
|                                   | between these features.              |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | **Tolerance** - The default is .001  |
|                                   | meters.                              |
+-----------------------------------+--------------------------------------+
| **Correction**                    | Correction requires operator review  |
|                                   | to consider whether the features     |
|                                   | should be moved apart, the geometry  |
|                                   | edited, or left alone.               |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | None                                 |
+-----------------------------------+--------------------------------------+
:::

[![](arrowright.gif){#i343882 .expandicon border="0"}Shared
Face](javascript:toggleBlock('343882') "Shared Face"){#h343882
.expandingblocktemplate target="_self"}

::: {#d343882 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------------------+
| **Description**                   | Area features that overlap (share a common face) |
|                                   | where this situation is considered invalid for   |
|                                   | their feature types.                             |
|                                   |                                                  |
|                                   | ![light_bulb_icon](light_bulb_icon.png){#f769381 |
|                                   | .sgialloutputslinkedimaginetemplate height="40"  |
|                                   | width="40" vspace="0" hspace="0" align="bottom"  |
|                                   | border="0"} This anomaly is dependent on the     |
|                                   | class of the features involved.  It might be     |
|                                   | correct for a feature of a specific class to     |
|                                   | share faces with features of one class but not   |
|                                   | another.  This distinguishes it from other       |
|                                   | anomalies.                                       |
|                                   |                                                  |
|                                   | ![](o342329.png){#f342329                        |
|                                   | .hgdalloutputslinkedgeomediatemplate             |
|                                   | height="325" width="473" vspace="0" hspace="0"   |
|                                   | align="bottom" border="0"}                       |
|                                   |                                                  |
|                                   | The example above shows a vegetation area        |
|                                   | (green) and a lake (blue) overlapping.  The      |
|                                   | overlapping space is shown in yellow.  For the   |
|                                   | product or database being generated, it has been |
|                                   | specified that lake and vegetation areas cannot  |
|                                   | share the same space.  Therefore the space shown |
|                                   | in yellow designates an illegally shared face.   |
|                                   |  Note that areas of different types can overlap  |
|                                   | and not be an illegally shared face.  Feature    |
|                                   | types are identified that specify that they      |
|                                   | cannot share space.                              |
+-----------------------------------+--------------------------------------------------+
| **Related Anomalies**             | None                                             |
+-----------------------------------+--------------------------------------------------+
| **Detection**                     | The area features involved and the geometry      |
|                                   | defining the face that is shared.                |
+-----------------------------------+--------------------------------------------------+
| **Parameter**                     | None                                             |
+-----------------------------------+--------------------------------------------------+
| **Correction**                    | Assign the shared space occupied to one of the   |
|                                   | overlapping features (the one of highest         |
|                                   | priority).  Again, the priority of the features  |
|                                   | must be specified.  The face is removed from the |
|                                   | feature of lower priority.  If the lake is       |
|                                   | higher priority, resolving the illegally shared  |
|                                   | face produces the following.                     |
|                                   |                                                  |
|                                   | ![](o342330.png){#f342330                        |
|                                   | .hgdalloutputslinkedgeomediatemplate             |
|                                   | height="267" width="360" vspace="0" hspace="0"   |
|                                   | align="bottom" border="0"}                       |
+-----------------------------------+--------------------------------------------------+
| **Automatic Correction**          | None                                             |
+-----------------------------------+--------------------------------------------------+
:::

[![](arrowright.gif){#i343883 .expandicon
border="0"}Sliver](javascript:toggleBlock('343883') "Sliver"){#h343883
.expandingblocktemplate target="_self"}

::: {#d343883 .expandingblock style="display:none"}
+-----------------------------------+----------------------------------------------------+
| **Description**                   | A two-dimensional closed space that exists between |
|                                   | line and/or area boundaries.  In the example       |
|                                   | below, the line feature crosses into the area.     |
|                                   |   The yellow face belongs to the area, and is      |
|                                   | therefore a sliver.  A sliver is considered an     |
|                                   | anomaly when its dimension does not exceed some    |
|                                   | measurement.                                       |
|                                   |                                                    |
|                                   | ![](o342331.png){#f342331                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="187"  |
|                                   | width="487" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
+-----------------------------------+----------------------------------------------------+
| **Related Anomalies**             | Unbroken Intersecting Geometry.  Two line features |
|                                   | could cross creating a sliver and be unbroken.     |
|                                   |  Correcting the Sliver should take priority over   |
|                                   | this.                                              |
|                                   |                                                    |
|                                   | Non-Coincident Intersecting Geometry.  Two line    |
|                                   | features could cross creating a sliver where there |
|                                   | is no coincidence between the features.  Resolving |
|                                   | the sliver will in effect resolve the              |
|                                   | non-coincidence.  These cases should be detected   |
|                                   | solely as slivers and corrected this way.          |
|                                   |                                                    |
|                                   | Shared Edge.  It is possible that correcting a     |
|                                   | sliver could produce a Shared Edge anomaly.        |
+-----------------------------------+----------------------------------------------------+
| **Detection**                     | The following measurements can be made on a closed |
|                                   | region to distinguish a sliver anomaly from normal |
|                                   | characteristics:  area and perimeter.  In the      |
|                                   | example shown above, the area of the closed region |
|                                   | is shown in yellow.  The perimeter is the length   |
|                                   | of the boundary of the region.                     |
|                                   |                                                    |
|                                   | ![](o342332.png){#f342332                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="73"   |
|                                   | width="264" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
|                                   |                                                    |
|                                   | The measurements area and area/perimeter\^2 can be |
|                                   | used individually to determine a sliver.  For      |
|                                   | example, if the area is less than a threshold and  |
|                                   | the perimeter is greater than another threshold,   |
|                                   | the region is a sliver.                            |
|                                   |                                                    |
|                                   | ![light_bulb_icon](light_bulb_icon.png){#f769381_1 |
|                                   | .sgialloutputslinkedimaginetemplate height="40"    |
|                                   | width="40" vspace="0" hspace="0" align="bottom"    |
|                                   | border="0"}  For a circle, Area/Perimeter\^2 is    |
|                                   | (Pi \* radius\^2) / (Pi \* 2 \*radius)\^2 or 1 /   |
|                                   | (4 \* Pi).  As the circle becomes more like a      |
|                                   | sliver, this ratio will be less than this value.   |
|                                   |  For a perfect circle, the A/(P\^2)  is 1 /        |
|                                   | (2\*Pi).  For a square, the value is 1/16.  For a  |
|                                   | rectangle, the sliver value can be calculated as   |
|                                   | b/(4\*(b+1)\^2) where sides of the rectangle are x |
|                                   | and bx.                                            |
+-----------------------------------+----------------------------------------------------+
| **Parameter**                     | **Mode** - The default is Area.\                   |
|                                   | **Area**  - The default is .001 square meters.     |
+-----------------------------------+----------------------------------------------------+
| **Correction**                    | Correction of a sliver can be as simple as         |
|                                   | assigning the sliver to one feature and/or         |
|                                   | removing it from another.  In the example above,   |
|                                   | the sliver is created from an area and a line.     |
|                                   |  Adjusting the line to follow the geometry of the  |
|                                   | area is an option.  For the example above, the     |
|                                   | results are as follows.                            |
|                                   |                                                    |
|                                   | ![](o342333.png){#f342333                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="164"  |
|                                   | width="469" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
+-----------------------------------+----------------------------------------------------+
| **Automatic Correction**          | None                                               |
+-----------------------------------+----------------------------------------------------+
:::

[![](arrowright.gif){#i343884 .expandicon
border="0"}Gap](javascript:toggleBlock('343884') "Gap"){#h343884
.expandingblocktemplate target="_self"}

::: {#d343884 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | A two-dimensional closed space that  |
|                                   | exists between line and/or area      |
|                                   | boundaries.  In the example below,   |
|                                   | the line does not cross into the     |
|                                   | area.  The yellow face does not      |
|                                   | belong to the area, and is therefore |
|                                   | a gap rather than a sliver.   A gap  |
|                                   | is considered an anomaly when its    |
|                                   | dimension does not exceed some       |
|                                   | measurement.                         |
|                                   |                                      |
|                                   | ![](o342334.png){#f342334            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="187" width="487" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | Unbroken Intersecting Geometry.  Two |
|                                   | line features could cross creating a |
|                                   | gap and be unbroken.  Correcting the |
|                                   | gap should take priority over this.  |
|                                   |                                      |
|                                   | Non-Coincident Intersecting          |
|                                   | Geometry.  Two line features could   |
|                                   | cross creating a gap where there is  |
|                                   | no coincidence between the features. |
|                                   |  Resolving the gap will in effect    |
|                                   | resolve the non-coincidence.  These  |
|                                   | cases should be detected solely as   |
|                                   | gaps and corrected this way.         |
|                                   |                                      |
|                                   | Shared Edge.  It is quite possible   |
|                                   | that correcting a gap could produce  |
|                                   | a Shared Edge Anomaly.               |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The following measurements can be    |
|                                   | made on a closed region to           |
|                                   | distinguish a gap anomaly from       |
|                                   | normal characteristics:  area and    |
|                                   | perimeter.  In the example shown     |
|                                   | above, the area of the closed region |
|                                   | is shown in yellow.  The perimeter   |
|                                   | is the length of the boundary of the |
|                                   | region.                              |
|                                   |                                      |
|                                   | ![](o342332.png){#f342332_1          |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="73" width="264" vspace="0"   |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   | The measurements area and            |
|                                   | area/perimeter\^2 can be used        |
|                                   | individually to determine a gap.     |
|                                   |  For example, if the area is less    |
|                                   | than a threshold and the perimeter   |
|                                   | is greater than another threshold,   |
|                                   | the region is a gap.                 |
|                                   |                                      |
|                                   | **Note:**  For a circle,             |
|                                   | Area/Perimeter\^2 is (Pi \*          |
|                                   | radius\^2) / (Pi \* 2 \*radius)\^2   |
|                                   | or 1 / (4 \* Pi).  As the circle     |
|                                   | becomes more like a sliver, this     |
|                                   | ratio will be less than this value.  |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | **Mode** - The default is Area.\     |
|                                   | **Area** - The default is .001       |
|                                   | square meters.                       |
+-----------------------------------+--------------------------------------+
| **Correction**                    | Correction of a gap can be as simple |
|                                   | as assigning the sliver to one       |
|                                   | feature and/or removing it from      |
|                                   | another.  In the example above, the  |
|                                   | gap is created from an area and a    |
|                                   | line.  Adjusting the line to follow  |
|                                   | the geometry of the area is an       |
|                                   | option.  For the example above, the  |
|                                   | results are as follows.              |
|                                   |                                      |
|                                   | ![](o342335.png){#f342335            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="187" width="487" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | None                                 |
+-----------------------------------+--------------------------------------+
:::

[![](arrowright.gif){#i343885 .expandicon border="0"}Dead
End](javascript:toggleBlock('343885') "Dead End"){#h343885
.expandingblocktemplate target="_self"}

::: {#d343885 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | A line feature that does not         |
|                                   | terminate (both start and end) on    |
|                                   | another feature.  If the length of   |
|                                   | this line feature is less than some  |
|                                   | specified tolerance, it is           |
|                                   | considered an anomaly.               |
|                                   |                                      |
|                                   | ![](o342336.png){#f342336            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="417" width="487" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   | In the example above, only Line B    |
|                                   | meets the specifications of being an |
|                                   | anomaly.  Line A has a length less   |
|                                   | than the specified tolerance, but it |
|                                   | terminates on other line features;   |
|                                   | therefore, it is not considered an   |
|                                   | anomaly.  Line C does not terminate  |
|                                   | on another line feature but its      |
|                                   | length is greater than the tolerance |
|                                   | value; therefore, it is not an       |
|                                   | anomaly.  Line B has a length less   |
|                                   | than the specified tolerance and     |
|                                   | does not both start and end on       |
|                                   | another feature; therefore, it is a  |
|                                   | Dead End anomaly.                    |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | None                                 |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The line feature and its geometry.   |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | **Tolerance** - The default is .001  |
|                                   | meters.                              |
+-----------------------------------+--------------------------------------+
| **Correction**                    | Remove the feature.                  |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | The line defining the dead end is    |
|                                   | deleted.                             |
+-----------------------------------+--------------------------------------+
:::

#### Standard Anomalies (Connectivity Validation) {#t341766 .heading4}

[![](arrowright.gif){#i343886 .expandicon
border="0"}Overshoot](javascript:toggleBlock('343886') "Overshoot"){#h343886
.expandingblocktemplate target="_self"}

::: {#d343886 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | A line extends past another line or  |
|                                   | area boundary.  The distance the     |
|                                   | line feature extends past the other  |
|                                   | feature is less than a specified     |
|                                   | distance.                            |
|                                   |                                      |
|                                   | ![](o342316.png){#f342316            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="305" width="477" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   | In the example above, Line A extends |
|                                   | past Line C a distance less than the |
|                                   | specified distance (overshoot        |
|                                   | tolerance).  Therefore, the          |
|                                   | relationship of Line A to Line C     |
|                                   | represents an overshoot.  Line B     |
|                                   | extends past Line C a distance       |
|                                   | greater than the tolerance, and      |
|                                   | therefore does not represent an      |
|                                   | overshoot.                           |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | Unbroken Intersecting Geometry.  An  |
|                                   | overshoot could also be a case of    |
|                                   | Unbroken Intersecting Geometry.  If  |
|                                   | this is the case, the overshoot      |
|                                   | should be corrected which will       |
|                                   | correct Unbroken Intersecting        |
|                                   | Geometry.  An overshoot that is also |
|                                   | an Unbroken Intersecting Geometry    |
|                                   | should be identified solely as an    |
|                                   | Overshoot and corrected as such.     |
|                                   |                                      |
|                                   | Non-Coincident Intersecting          |
|                                   | Geometry.  An Overshoot is usually   |
|                                   | also Non-Coincident.                 |
|                                   |                                      |
|                                   | Intersecting Geometry.  Correcting   |
|                                   | the Overshoot corrects the           |
|                                   | Non-Coincident Intersecting          |
|                                   | Geometry.                            |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The two features and the linear      |
|                                   | geometry that define the overshoot.  |
|                                   |  The line segment where the          |
|                                   | overshooting line extends past the   |
|                                   | overshot line.                       |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | **Tolerance** - The default value is |
|                                   | .001 meters.                         |
+-----------------------------------+--------------------------------------+
| **Correction**                    | Delete the part of the line that     |
|                                   | extends past the overshot line.  In  |
|                                   | this case, delete the part of Line A |
|                                   | that extends past Line C.            |
|                                   |                                      |
|                                   | ![](o342317.png){#f342317            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="275" width="461" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | The part of the line that extends    |
|                                   | past the intersected feature is      |
|                                   | deleted so that the two lines        |
|                                   | intersect at the endpoint of the     |
|                                   | overshooting line.                   |
+-----------------------------------+--------------------------------------+
:::

[![](arrowright.gif){#i343887 .expandicon
border="0"}Undershoot](javascript:toggleBlock('343887') "Undershoot"){#h343887
.expandingblocktemplate target="_self"}

::: {#d343887 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | A line feature does not extend       |
|                                   | completely to a line or area         |
|                                   | boundary.  The line feature in       |
|                                   | question is within a specified       |
|                                   | distance of the line or area         |
|                                   | boundary it undershoots.             |
|                                   |                                      |
|                                   | ![](o342318.png){#f342318            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="305" width="451" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   | In the example above, the endpoint   |
|                                   | of Line A is within the specified    |
|                                   | distance (undershoot tolerance) of   |
|                                   | Line C.  Therefore, the relationship |
|                                   | of Line A to Line C represents an    |
|                                   | undershoot.  Line B is not within    |
|                                   | the specified tolerance of Line C;   |
|                                   | therefore, it does not represent an  |
|                                   | undershoot.                          |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | Node Mismatch.  Two linear features  |
|                                   | could create an undershoot that also |
|                                   | could be a Node Mismatch.  For these |
|                                   | instances resolving the Node         |
|                                   | Mismatch is probably the correct     |
|                                   | course of action.  Features that     |
|                                   | define a Node Mismatch should not be |
|                                   | identified as an Undershoot.         |
|                                   |                                      |
|                                   | Overshoot.  Resolving an Undershoot  |
|                                   | could create an Overshoot.           |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The two features and the location    |
|                                   | where the undershoot occurs.  The    |
|                                   | endpoint of the undershooting        |
|                                   | feature along with the location on   |
|                                   | the undershot feature where          |
|                                   | projection would occur.              |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | **Tolerance** - The default value is |
|                                   | .001 meters.                         |
+-----------------------------------+--------------------------------------+
| **Correction**                    | The undershoot distance is           |
|                                   | calculated as the distance from the  |
|                                   | line endpoint to its **projected**   |
|                                   | intersection with the undershot      |
|                                   | line.  The correction is to extend   |
|                                   | the line in its original direction   |
|                                   | to the projected intersection.  In   |
|                                   | the example, extend Line A to meet   |
|                                   | Line C.                              |
|                                   |                                      |
|                                   | ![](o342319.png){#f342319            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="305" width="451" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | The line is extended in its original |
|                                   | direction until it meets the other   |
|                                   | line.                                |
+-----------------------------------+--------------------------------------+
:::

[![](arrowright.gif){#i343888 .expandicon border="0"}Unbroken
Intersecting
Geometry](javascript:toggleBlock('343888') "Unbroken Intersecting Geometry"){#h343888
.expandingblocktemplate target="_self"}

::: {#d343888 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | Linear features that cross over or   |
|                                   | overlap instead of intersecting only |
|                                   | at their endpoints.                  |
|                                   |                                      |
|                                   | ![](o342320.png){#f342320            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="169" width="399" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | Non-Coincident Intersecting          |
|                                   | Geometry.  Two crossing features can |
|                                   | be both unbroken and                 |
|                                   | non-intersecting, unbroken only, or  |
|                                   | non-coincident only.  Resolution of  |
|                                   | the Unbroken Intersecting Geometry   |
|                                   | may require it to be made coincident |
|                                   | even if it is not identified as an   |
|                                   | anomaly.                             |
|                                   |                                      |
|                                   | Overshoot.  Unbroken Intersecting    |
|                                   | Geometry that is also an Overshoot   |
|                                   | should be identified as an Overshoot |
|                                   | only and resolved as an Overshoot.   |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The two crossing features and the    |
|                                   | location of their intersection.      |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | None                                 |
+-----------------------------------+--------------------------------------+
| **Correction**                    | Unbroken Intersecting Geometry can   |
|                                   | be corrected by splitting the        |
|                                   | features that cross over into        |
|                                   | multiple features.  In the example   |
|                                   | below, Line 1 and Line 2 are both    |
|                                   | split into two lines.  The           |
|                                   | intersection point serves as the     |
|                                   | point where the two lines are split. |
|                                   |                                      |
|                                   | ![](o342321.png){#f342321            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="241" width="384" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | The unbroken feature is split into   |
|                                   | two separate features at the point   |
|                                   | of intersection.                     |
+-----------------------------------+--------------------------------------+
:::

[![](arrowright.gif){#i343889 .expandicon border="0"}Non-Coincident
Intersecting
Geometry](javascript:toggleBlock('343889') "Non-Coincident Intersecting Geometry"){#h343889
.expandingblocktemplate target="_self"}

::: {#d343889 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | A line or areas cross over one       |
|                                   | another without corresponding        |
|                                   | vertices at the intersection points. |
|                                   |                                      |
|                                   | ![](o342322.png){#f342322            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="241" width="431" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   | Non-coincident intersecting geometry |
|                                   | anomalies occur not only at the      |
|                                   | point of intersection between two    |
|                                   | features, but also when features     |
|                                   | share a linear segment.  If points   |
|                                   | on the shared segment do not belong  |
|                                   | to all features that share that      |
|                                   | segment, the points are considered   |
|                                   | anomalies.                           |
|                                   |                                      |
|                                   | ![](o342323.png){#f342323            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="183" width="435" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | Unbroken Intersecting Geometry.  Two |
|                                   | crossing features may be both        |
|                                   | unbroken and non-intersecting,       |
|                                   | unbroken only, or non-coincident     |
|                                   | only.                                |
|                                   |                                      |
|                                   | Overshoot.  Non-Coincident           |
|                                   | Intersecting Geometry that is also   |
|                                   | an overshoot should be identified as |
|                                   | an Overshoot only and resolved as an |
|                                   | Overshoot.                           |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The two crossing features and the    |
|                                   | location of their intersection.      |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | None                                 |
+-----------------------------------+--------------------------------------+
| **Correction**                    | Insert vertices on the features at   |
|                                   | the location of the intersection.    |
|                                   |                                      |
|                                   | ![](o342324.png){#f342324            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="236" width="427" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | A vertex is added to the feature at  |
|                                   | the point of intersection.           |
+-----------------------------------+--------------------------------------+
:::

[![](arrowright.gif){#i343890 .expandicon border="0"}Node
Mismatch](javascript:toggleBlock('343890') "Node Mismatch"){#h343890
.expandingblocktemplate target="_self"}

::: {#d343890 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | The endpoints of lines and/or point  |
|                                   | features are within a specified      |
|                                   | distance of one another.             |
|                                   |                                      |
|                                   | ![](o342325.png){#f342325            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="266" width="397" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   | In the example above, three lines    |
|                                   | terminate within a specified         |
|                                   | distance of one another.   The       |
|                                   | distance from each node to the other |
|                                   | nodes is less than the specified     |
|                                   | tolerance value.  Therefore, this    |
|                                   | situation is a node mismatch.        |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | Undershoot.  A Node Mismatch could   |
|                                   | also be identified as an Undershoot. |
|                                   |  For these instances, the anomaly    |
|                                   | should be identified as a Node       |
|                                   | Mismatch and corrected as a Node     |
|                                   | Mismatch.                            |
|                                   |                                      |
|                                   | Broken Line.  A Broken Line appears  |
|                                   | to be a special case of a Node       |
|                                   | Mismatch.  These two anomalies       |
|                                   | should be distinguishable.           |
|                                   |  Anomalies that are Broken Lines     |
|                                   | should be identified as Broken Lines |
|                                   | and resolved as Broken Lines.        |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The features and the nodes of the    |
|                                   | features that are in close           |
|                                   | proximity.                           |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | **Tolerance** - The default is .001  |
|                                   | meters.\                             |
|                                   | **Intersections** - Specifies        |
|                                   | whether intersection nodes are       |
|                                   | considered.  The default is          |
|                                   | **Exclude**.                         |
+-----------------------------------+--------------------------------------+
| **Correction**                    | Node Mismatches can be corrected in  |
|                                   | two ways.  The first correction is   |
|                                   | averaging the coordinate values of   |
|                                   | all the nodes in question and moving |
|                                   | the offending nodes to that          |
|                                   | location.                            |
|                                   |                                      |
|                                   | ![](o342326.png){#f342326            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="205" width="397" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   | In the second correction, if one     |
|                                   | feature takes precedence over the    |
|                                   | others, the endpoints of the other   |
|                                   | features can be moved to the         |
|                                   | endpoint of higher precedence.  This |
|                                   | may require the operator to make a   |
|                                   | choice.  In the example below, nodes |
|                                   | B and C are moved to A, which is the |
|                                   | node of higher priority.             |
|                                   |                                      |
|                                   | ![](o342327.png){#f342327            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="196" width="397" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | In simple cases where the anomalous  |
|                                   | features are the end points of line  |
|                                   | or point nodes, the coordinates of   |
|                                   | all nodes are averaged, and the      |
|                                   | nodes are moved to the new location. |
|                                   |  If one of the nodes is defined by   |
|                                   | an intersection, no automatic        |
|                                   | resolution is possible.  In          |
|                                   | addition, no secondary mismatches    |
|                                   | can exist.  That is, for a group of  |
|                                   | features that mismatch, each feature |
|                                   | in the group must meet the mismatch  |
|                                   | criteria with every other feature in |
|                                   | that group and must not mismatch     |
|                                   | with features outside the group.     |
+-----------------------------------+--------------------------------------+
:::

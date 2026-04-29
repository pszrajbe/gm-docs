#### Z (Height) Anomalies (Geometric Validations) {#t341780 .heading4}

[![](arrowright.gif){#i343938 .expandicon border="0"}Area not closed in
Z-plane](javascript:toggleBlock('343938') "Area Not Closed in Z Plane"){#h343938
.expandingblocktemplate target="_self"}

::: {#d343938 .expandingblock style="display:none"}
  -------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Description**            Area features whose first and last point do not have the same Z value or are not within specified acceptable range.
  **Related Anomalies**      Area not Closed in Z Plane.  Resolution of an Unclosed Area anomaly could create an Area not Closed in Z Plane anomaly.
  **Detection**              The feature geometry along with the first and last point of the area feature.  The anomaly geometry is a geometry collection containing two points.  These points correspond to the first and last point of the area.
  **Parameter**              **Tolerance** - The maximum allowed variation in Z between the first and last point of the area.  The default value is .0002 meters.
  **Automatic Correction**   The Z coordinates of the first and last vertices of the area are averaged.  The Z coordinates of the first and last vertices are modified to be the average value.
  -------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

[![](arrowright.gif){#i343939 .expandicon border="0"}Z out of
range](javascript:toggleBlock('343939') "Z Out of Range"){#h343939
.expandingblocktemplate target="_self"}

::: {#d343939 .expandingblock style="display:none"}
  -------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Description**            Features with Z coordinates that do not fall within a specified range (min and max).
  **Related Anomalies**      Monotonic.  A feature with Z Out of Range could quite likely cause a Monotonic anomaly.  Resolution of the Z out of Range would need to be considered with the resolution of the Monotonic problem.
  **Detection**              The feature geometry along with all the vertices that are not within the allowed Z range.  The anomaly geometry is a geometry collection containing all the points where the Z coordinate is out of range.
  **Parameter**              **Maximum Z** and **Minimum Z** - The maximum and minimum allowed values of Z.  The default value is set to +1000/-1000 meters.
  **Automatic Correction**   None
  -------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

[![](arrowright.gif){#i343940 .expandicon border="0"}Not
monotonic](javascript:toggleBlock('343940') "Not Monotonic"){#h343940
.expandingblocktemplate target="_self"}

::: {#d343940 .expandingblock style="display:none"}
+-----------------------------------+-----------------------------------+
| **Description**                   | *Monotonic* refers to linear      |
|                                   | features with Z coordinates that  |
|                                   | continually increase or decrease  |
|                                   | as the coordinates are traversed. |
|                                   |  An example of a feature that     |
|                                   | should be monotonic is a drainage |
|                                   | feature.  The elevation or Z      |
|                                   | values should decrease as the     |
|                                   | feature is traversed in the       |
|                                   | direction of the water flow.  If  |
|                                   | the Z values change direction     |
|                                   | while traversing, the feature is  |
|                                   | not monotonic.                    |
|                                   |                                   |
|                                   | A noise tolerance or threshold    |
|                                   | should be supplied to allow for   |
|                                   | the filtering out of situations   |
|                                   | that are considered noise.  In    |
|                                   | other words, the feature may be   |
|                                   | monotonic within some allowed     |
|                                   | fluctuation.                      |
+-----------------------------------+-----------------------------------+
| **Related Anomalies**             | Z out of Range.  The Monotonic    |
|                                   | anomaly should take precedence    |
|                                   | over the Z out of Range.          |
+-----------------------------------+-----------------------------------+
| **Detection**                     | The vertices where the geometry   |
|                                   | deviates from its designated      |
|                                   | direction (uphill/downhill) area  |
|                                   | identified.  The anomaly geometry |
|                                   | is a geometry collection          |
|                                   | containing all the points where   |
|                                   | the direction is not maintained.  |
+-----------------------------------+-----------------------------------+
| **Parameter**                     | **Tolerance** - The maximum       |
|                                   | allowed variation in Z.  The      |
|                                   | default value is set to 1.0       |
|                                   | meters.                           |
+-----------------------------------+-----------------------------------+
| **Automatic Correction**          | None                              |
+-----------------------------------+-----------------------------------+
:::

[![](arrowright.gif){#i343941 .expandicon border="0"}Not
flat](javascript:toggleBlock('343941') "Not Flat"){#h343941
.expandingblocktemplate target="_self"}

::: {#d343941 .expandingblock style="display:none"}
+-----------------------------------+-----------------------------------+
| **Description**                   | *Flatness* refers to features     |
|                                   | with Z coordinates that are all   |
|                                   | within a specified range of one   |
|                                   | another.  The coordinates of the  |
|                                   | feature are at the same           |
|                                   | elevation.  A shoreline may be an |
|                                   | example of a feature that should  |
|                                   | be flat. Features whose Z         |
|                                   | coordinates are not within a      |
|                                   | specified range are considered    |
|                                   | \"not flat.\"                     |
|                                   |                                   |
|                                   | A noise tolerance or threshold    |
|                                   | should be supplied to allow for   |
|                                   | the filtering out of situations   |
|                                   | that are considered noise.  In    |
|                                   | other words, the feature may be   |
|                                   | flat within some allowed range of |
|                                   | deviation.                        |
+-----------------------------------+-----------------------------------+
| **Related Anomalies**             | Z out of Range.  The Not Flat     |
|                                   | anomaly should take precedence    |
|                                   | over the Z out of Range.          |
+-----------------------------------+-----------------------------------+
| **Detection**                     | The two vertices representing the |
|                                   | maximum and minimum Z values of   |
|                                   | the area are identified.  The     |
|                                   | anomaly geometry is a geometry    |
|                                   | collection containing two points  |
|                                   | corresponding to the minimum and  |
|                                   | maximum Z values of the geometry. |
+-----------------------------------+-----------------------------------+
| **Parameter**                     | **Tolerance** - The maximum       |
|                                   | allowed variation in Z for a      |
|                                   | geometry.  The default value is   |
|                                   | set to 1.0 meters.                |
+-----------------------------------+-----------------------------------+
| **Automatic Correction**          | None                              |
+-----------------------------------+-----------------------------------+
:::

[![](arrowright.gif){#i343942 .expandicon border="0"}Z
breaks](javascript:toggleBlock('343942') "Z Breaks"){#h343942
.expandingblocktemplate target="_self"}

::: {#d343942 .expandingblock style="display:none"}
  -------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Description**            Features with consecutive vertices at the same XY location but with different Z\'s.
  **Related Anomalies**      Kickback/Duplicate Point.  The Kickback/Duplicate Point 2-D anomaly should not be corrected if a consideration is to be made in 3-D.  Strictly correcting the 2-D anomaly may throw away the wrong Z.
  **Detection**              The point where the Z break occurs.  The anomaly geometry is a point corresponding to the location where the break occurs.
  **Parameter**              None
  **Automatic Correction**   The Z component of the two duplicate vertices are averaged and assigned to one of the points.  The other is thrown away.
  -------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

[![](arrowright.gif){#i343943 .expandicon border="0"}Z
spike](javascript:toggleBlock('343943') "Z Spike"){#h343943
.expandingblocktemplate target="_self"}

::: {#d343943 .expandingblock style="display:none"}
+-----------------------------------+-----------------------------------+
| **Description**                   | Z Spike refers to consecutive     |
|                                   | vertices on a line or area        |
|                                   | boundary that have an abrupt      |
|                                   | change in elevation or Z value.   |
|                                   |  A parameter is required to       |
|                                   | distinguish between situations    |
|                                   | which are anomalies and those     |
|                                   | which are not.                    |
|                                   |                                   |
|                                   | You can resolve this anomaly      |
|                                   | interactively by editing the Z    |
|                                   | values of the vertices that       |
|                                   | define the spike.                 |
+-----------------------------------+-----------------------------------+
| **Related Anomalies**             | None                              |
+-----------------------------------+-----------------------------------+
| **Detection**                     | The two points where the change   |
|                                   | in Z value exceeds the allowed    |
|                                   | tolerance.  The anomaly geometry  |
|                                   | is a geometry collection          |
|                                   | containing two points             |
|                                   | corresponding to the location of  |
|                                   | the spike.                        |
+-----------------------------------+-----------------------------------+
| **Parameter**                     | **Height** - The maximum allowed  |
|                                   | change in Z between successive    |
|                                   | vertices.  The default value is   |
|                                   | set to 1000 meters.               |
+-----------------------------------+-----------------------------------+
| **Automatic Correction**          | None                              |
+-----------------------------------+-----------------------------------+
:::

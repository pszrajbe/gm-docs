#### Standard Anomalies (Geometric Validation) {#t341779 .heading4}

[![](arrowright.gif){#i343925 .expandicon border="0"}Empty
geometry](javascript:toggleBlock('343925') "Empty Geometry"){#h343925
.expandingblocktemplate target="_self"}

::: {#d343925 .expandingblock style="display:none"}
  -------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Description**            Features that have empty geometry components (for example, a composite or collection without any components or a geometry that is returned as an empty variant) are recognized as Empty Geometry anomalies.
  **Related Anomalies**      None
  **Detection**              The anomaly geometry is empty.
  **Parameter**              None
  **Automatic Correction**   Features are deleted.
  -------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

[![](arrowright.gif){#i343926 .expandicon border="0"}Unknown
geometry](javascript:toggleBlock('343926') "Unknown Geometry"){#h343926
.expandingblocktemplate target="_self"}

::: {#d343926 .expandingblock style="display:none"}
  -------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Description**            Features whose geometry type is not recognized by GeoMedia.  Valid types are point, oriented point, line, polyline, composite polyline, polygon, rectangle, composite polygon, boundary, collection, text.
  **Related Anomalies**      None
  **Detection**              The anomaly geometry is empty.
  **Parameter**              None
  **Automatic Correction**   None
  -------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

[![](arrowright.gif){#i343927 .expandicon border="0"}Invalid
geometry](javascript:toggleBlock('343927') "Invalid Geometry"){#h343927
.expandingblocktemplate target="_self"}

::: {#d343927 .expandingblock style="display:none"}
  -------------------------- --------------------------------------------------------------------------
  **Description**            Features whose geometry type does not match the geometry\'s delineation.
  **Related Anomalies**      None
  **Detection**              The anomaly geometry is empty.
  **Parameter**              None
  **Automatic Correction**   None
  -------------------------- --------------------------------------------------------------------------
:::

[![](arrowright.gif){#i343928 .expandicon border="0"}Too few
vertices](javascript:toggleBlock('343928') "Too Few Vertices"){#h343928
.expandingblocktemplate target="_self"}

::: {#d343928 .expandingblock style="display:none"}
  -------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Description**            Features whose geometry has too few vertices for its geometry type.  An area with only two points and a line with only one point are examples of this type of anomaly.
  **Related Anomalies**      None
  **Detection**              The anomaly geometry contains the original feature geometry.
  **Parameter**              None
  **Automatic Correction**   Features are deleted.
  -------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

[![](arrowright.gif){#i343929 .expandicon border="0"}Uncontained
holes](javascript:toggleBlock('343929') "Uncontained Holes"){#h343929
.expandingblocktemplate target="_self"}

::: {#d343929 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | Area features with inner boundaries  |
|                                   | (holes) that are not contained       |
|                                   | (totally or partially) within the    |
|                                   | outer boundary.                      |
|                                   |                                      |
|                                   | ![](o342375.png){#f342375            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="191" width="480" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | None                                 |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The anomaly geometry is a geometry   |
|                                   | collection containing two polygons   |
|                                   | corresponding to the outer boundary  |
|                                   | and the uncontained hole.            |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | None                                 |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | None                                 |
+-----------------------------------+--------------------------------------+
:::

[![](arrowright.gif){#i343930 .expandicon border="0"}Unclosed
areas](javascript:toggleBlock('343930') "Unclosed Areas"){#h343930
.expandingblocktemplate target="_self"}

::: {#d343930 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | Area features whose boundary does    |
|                                   | not close; that is,  the first and   |
|                                   | last point of the boundary do not    |
|                                   | have the same coordinate values.     |
|                                   |                                      |
|                                   | ![](o342376.png){#f342376            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="175" width="400" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | Area Not Closed in Z Plane.          |
|                                   |  Resolution of an Unclosed Area      |
|                                   | anomaly could create an Area Not     |
|                                   | Closed in Z Plane anomaly.  An area  |
|                                   | that is an Unclosed Area (not closed |
|                                   | in XY plane) will not be detected as |
|                                   | an Area Not Closed in Z Plane        |
|                                   | anomaly even if the first and last   |
|                                   | points are not at the same location. |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The first and last points of the     |
|                                   | boundary are identified.  The        |
|                                   | anomaly geometry is a geometry       |
|                                   | collection containing two points     |
|                                   | corresponding to the first and last  |
|                                   | point of the area.                   |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | None                                 |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | A new point is added to the geometry |
|                                   | corresponding to the location of the |
|                                   | first point of the boundary.         |
+-----------------------------------+--------------------------------------+
:::

[![](arrowright.gif){#i343931 .expandicon border="0"}Overlapping
holes](javascript:toggleBlock('343931') "Overlapping Holes"){#h343931
.expandingblocktemplate target="_self"}

::: {#d343931 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | Area features whose inner boundaries |
|                                   | (holes) overlap one another.         |
|                                   |                                      |
|                                   | ![](o342377.png){#f342377            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="300" width="350" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | None                                 |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The geometry of the two holes is     |
|                                   | identified.  The anomaly geometry is |
|                                   | a geometry collection containing two |
|                                   | polygons corresponding to the two    |
|                                   | holes that overlap.                  |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | None                                 |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | None                                 |
+-----------------------------------+--------------------------------------+
:::

[![](arrowright.gif){#i343932 .expandicon border="0"}Zero-length
lines](javascript:toggleBlock('343932') "Zero Length Lines"){#h343932
.expandingblocktemplate target="_self"}

::: {#d343932 .expandingblock style="display:none"}
  -------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Description**            Linear features whose coordinates all occupy the same XY location.
  **Related Anomalies**      Kickback/Duplicate Point.  A Zero-Length Line is a special case of a Kickback/Duplicate Point.  A feature that is a Zero-Length Line should be detected as such and not detected as a Kickback/Duplicate Point.  Note that resolution of a duplicate point is accomplished by deleting the duplicate points.  This will not resolve the anomaly for a Zero-Length Line; therefore, this anomaly should be resolved as a Zero-Length Line.  Short Vector.
  **Detection**              The original feature geometry.  The anomaly geometry is a polyline containing the points in the original geometry.
  **Parameter**              None
  **Automatic Correction**   Features are deleted.
  -------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

[![](arrowright.gif){#i343933 .expandicon border="0"}Zero-coverage
areas](javascript:toggleBlock('343933') "Zero Coverage Areas"){#h343933
.expandingblocktemplate target="_self"}

::: {#d343933 .expandingblock style="display:none"}
  -------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Description**            Area features that have no area (that is, the vertices are all collinear).
  **Related Anomalies**      Kickback/Duplicate Point.  A Zero-Coverage Area is a special case of a Kickback/Duplicate Point.  A feature that is a Zero-Coverage Area should be detected as such and not detected as a Kickback/Duplicate Point.  Note that resolution of a duplicate point is accomplished by deleting the duplicate points.  This will not resolve the anomaly for a Zero-Coverage Area; therefore, this anomaly should be resolved as a Zero-Coverage Area.  Loop in Area.  In certain instances (where the number of segments of the Area is greater than 1), a Zero Coverage Area could be detected as a Loop in Area.  In these instances, the anomaly will be detected as both anomaly types (Loop in Area and Zero-Coverage Area).
  **Detection**              The anomaly geometry is a polyline containing the points in the original geometry.
  **Parameter**              None
  **Automatic Correction**   Features are deleted.
  -------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

[![](arrowright.gif){#i343934 .expandicon border="0"}Invalid
coordinates](javascript:toggleBlock('343934') "Invalid Coordinates"){#h343934
.expandingblocktemplate target="_self"}

::: {#d343934 .expandingblock style="display:none"}
  -------------------------- ---------------------------------------------------------------------------------------------------------
  **Description**            Features with a coordinate value (X, Y, or Z) whose absolute value is greater than Ginfinity (1.0e+30).
  **Related Anomalies**      None
  **Detection**              The original feature geometry.
  **Parameter**              None
  **Automatic Correction**   None
  -------------------------- ---------------------------------------------------------------------------------------------------------
:::

[![](arrowright.gif){#i343935 .expandicon border="0"}Area
loop](javascript:toggleBlock('343935') "Area Loop"){#h343935
.expandingblocktemplate target="_self"}

::: {#d343935 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | Area features that contain a loop in |
|                                   | either the outer or inner            |
|                                   | boundaries.  No measurement is       |
|                                   | required as any loop is considered   |
|                                   | an anomaly.                          |
|                                   |                                      |
|                                   | ![](o342378.png){#f342378            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="126" width="196" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   |                                      |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | Zero-Coverage Area.  A Zero-Coverage |
|                                   | Area can also have a segment which   |
|                                   | will be detected as a Loop in Area.  |
|                                   |  In this case, the anomaly will be   |
|                                   | reported as both.  Kink.             |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The anomaly geometry is a geometry   |
|                                   | collection containing two polylines  |
|                                   | which correspond to the two segments |
|                                   | that intersect and thus form the     |
|                                   | loop.                                |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | None                                 |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | None                                 |
+-----------------------------------+--------------------------------------+
:::

[![](arrowright.gif){#i343936 .expandicon border="0"}Kickback/Duplicate
point](javascript:toggleBlock('343936') "Kickback/Duplicate Point"){#h343936
.expandingblocktemplate target="_self"}

::: {#d343936 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | Linear or area features where the    |
|                                   | geometry doubles back on itself.     |
|                                   |                                      |
|                                   | ![](o342379.png){#f342379            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="114" width="482" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   | **Note:**  The line above is defined |
|                                   | by a sequence of 10 vertices         |
|                                   | (A-B-C-D-C-D-E-F-G-H).  The sequence |
|                                   | D-C-D defines the kickback.          |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | Short Vector.  A duplicate point is  |
|                                   | special case of a Short Vector (a    |
|                                   | vector magnitude of zero or within   |
|                                   | the GeoMedia Positional Tolerance).  |
|                                   |  An anomaly will be considered a     |
|                                   | Short Vector only if the length is   |
|                                   | greater than the Position Tolerance  |
|                                   | (Duplicate Point) but less than the  |
|                                   | Short Vector Tolerance.  That means  |
|                                   | the Tolerance for the Short Vector   |
|                                   | anomaly should always be required to |
|                                   | be greater than the Positional       |
|                                   | Tolerance.                           |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The vertex or set of two vertices    |
|                                   | that defined the kickback.  The      |
|                                   | anomaly geometry is either a single  |
|                                   | point for a duplicate point          |
|                                   | (corresponds to the location of the  |
|                                   | duplicate point) or a geometry       |
|                                   | collection containing two vertices   |
|                                   | that represent the kickback.         |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | None                                 |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | A kickback is corrected by removing  |
|                                   | the vertices that create the         |
|                                   | kickback.  In the above example, the |
|                                   | second set of vertices at C and D    |
|                                   | are removed.  The line is defined by |
|                                   | the sequence of eight vertices       |
|                                   | (A-B-C-D-E-F-G-H).  This is a simple |
|                                   | case of a Kickback.                  |
+-----------------------------------+--------------------------------------+
:::

[![](arrowright.gif){#i343937 .expandicon border="0"}Invalid geometry
component](javascript:toggleBlock('343937') "Invalid Geometry Component"){#h343937
.expandingblocktemplate target="_self"}

::: {#d343937 .expandingblock style="display:none"}
+-----------------------------------+-----------------------------------+
| **Description**                   | Invalid Geometry Component refers |
|                                   | to those features whose geometry  |
|                                   | is syntactically correct (i.e.    |
|                                   | passed the check as specified by  |
|                                   | the Invalid Geometry anomaly) but |
|                                   | whose specification does not      |
|                                   | define a valid geometric          |
|                                   | component.  Included in the       |
|                                   | definition of invalid geometries  |
|                                   | are the following:                |
|                                   |                                   |
|                                   | 1.  Invalid Arc - The radius,     |
|                                   |     start end point of the arc    |
|                                   |     are not valid.                |
|                                   | 2.  Invalid Boundary - The        |
|                                   |     boundary\'s exterior or       |
|                                   |     interior components are not   |
|                                   |     polygons.                     |
|                                   | 3.  Discontinuous Composite - The |
|                                   |     composite does not form a     |
|                                   |     connected path.               |
+-----------------------------------+-----------------------------------+
| **Related Anomalies**             | None                              |
+-----------------------------------+-----------------------------------+
| **Detection**                     | The original feature geometry     |
+-----------------------------------+-----------------------------------+
| **Parameter**                     | None                              |
+-----------------------------------+-----------------------------------+
| **Automatic Correction**          | None                              |
+-----------------------------------+-----------------------------------+
:::

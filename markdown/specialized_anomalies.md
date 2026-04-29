#### Specialized Anomalies (Geometric Validation) {#t341778 .heading4}

[![](arrowright.gif){#i343917 .expandicon
border="0"}Kink](javascript:toggleBlock('343917') "Kink"){#h343917
.expandingblocktemplate target="_self"}

::: {#d343917 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | A Kink or Spike refers to linear or  |
|                                   | area features where there is a       |
|                                   | sudden divergence of the vertices    |
|                                   | that define the geometry.  A         |
|                                   | measurement is required to           |
|                                   | distinguish between kinks and what   |
|                                   | are considered normal                |
|                                   | characteristics of the feature.      |
|                                   |                                      |
|                                   | ![](o342380.png){#f342380            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="111" width="456" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   | In the above line, the vertex        |
|                                   | sequence A-B-C defines a sudden      |
|                                   | divergence of the line.  This        |
|                                   | divergence can be a kink.            |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | Kickback.  A Kickback is a special   |
|                                   | case of a Kink (The Kink Width of a  |
|                                   | Kickback is 0; therefore, the        |
|                                   | magnitude of the Spike approaches    |
|                                   | infinity).  A Kickback should not be |
|                                   | detected as a Kink.  A Kink will be  |
|                                   | detected only if the anomaly is not  |
|                                   | a Kickback.                          |
|                                   |                                      |
|                                   | Loop In Line/Loop In Area.  In       |
|                                   | certain instances, a Kink could also |
|                                   | be a Loop.  In these instances, the  |
|                                   | anomaly will be reported as both.    |
|                                   |  Note that resolution of a Kink that |
|                                   | is also a loop would yield the same  |
|                                   | results in either case.              |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The three vertices that create the   |
|                                   | kink.  The anomaly geometry is a     |
|                                   | geometry collection containing the   |
|                                   | three points corresponding to the    |
|                                   | kink.                                |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | **Tolerance** - A ratio of the       |
|                                   | height of the spike to the width.    |
|                                   |  It is dimensionless.  The default   |
|                                   | value is 10.                         |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | The middle vertex of the three       |
|                                   | vertices defining the kink is        |
|                                   | removed.                             |
+-----------------------------------+--------------------------------------+
:::

[![](arrowright.gif){#i343918 .expandicon border="0"}Loop in
line](javascript:toggleBlock('343918') "Loop in Line"){#h343918
.expandingblocktemplate target="_self"}

::: {#d343918 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | Loop in Line refers to linear        |
|                                   | features whose geometry creates a    |
|                                   | loop whose area is lessthan a        |
|                                   | specified tolerance.                 |
|                                   |                                      |
|                                   | ![](o342381.png){#f342381            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="116" width="483" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   | Unlike Loop in Area, not all Loop in |
|                                   | Line features are anomalies.  Only   |
|                                   | those loops whose size is less than  |
|                                   | the specified parameter are          |
|                                   | considered anomalies.                |
|                                   |                                      |
|                                   | In the above definition, small loops |
|                                   | are considered anomalies while       |
|                                   | larger ones are considered a normal  |
|                                   | characteristic.                      |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | Kink                                 |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The geometry defining the loop.  The |
|                                   | anomaly geometry contains a polyline |
|                                   | that is the geometry of the loop.    |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | **Area** - The size (area) of the    |
|                                   | loop.  The default value is the      |
|                                   | square of the GeoMedia positional    |
|                                   | tolerance.                           |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | The geometry defining the loop is    |
|                                   | removed from the line.               |
|                                   |                                      |
|                                   | ![](o342382.png){#f342382            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="57" width="486" vspace="0"   |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
+-----------------------------------+--------------------------------------+
:::

[![](arrowright.gif){#i343919 .expandicon border="0"}Short
vector](javascript:toggleBlock('343919') "Short Vector"){#h343919
.expandingblocktemplate target="_self"}

::: {#d343919 .expandingblock style="display:none"}
+-----------------------------------+--------------------------------------+
| **Description**                   | Short Vector refers to line or area  |
|                                   | features with two sequential         |
|                                   | vertices less than a user-specified  |
|                                   | tolerance from one another.          |
|                                   |                                      |
|                                   | ![](o342383.png){#f342383            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="132" width="496" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
|                                   |                                      |
|                                   | In the above example, the line has   |
|                                   | two sequential vertices (A and B)    |
|                                   | that are less than some specified    |
|                                   | tolerance from one another.  This    |
|                                   | defines the Short Vector Anomaly.    |
+-----------------------------------+--------------------------------------+
| **Related Anomalies**             | Kickback/Duplicate Point.  Loop In   |
|                                   | Line.                                |
+-----------------------------------+--------------------------------------+
| **Detection**                     | The two sequential points that       |
|                                   | define the short vector.  The        |
|                                   | anomaly geometry is a geometry       |
|                                   | collection containing the two points |
|                                   | corresponding to the two points that |
|                                   | define the short vector.             |
+-----------------------------------+--------------------------------------+
| **Parameter**                     | **Length** - The length of the       |
|                                   | vector between the two successive    |
|                                   | points.  The default value is the    |
|                                   | GeoMedia positional tolerance.       |
+-----------------------------------+--------------------------------------+
| **Automatic Correction**          | Correcting the Short Vector anomaly  |
|                                   | requires removal of the first vertex |
|                                   | in the sequence.  If three or more   |
|                                   | consecutive vertices are short       |
|                                   | vectors, the anomaly will not be     |
|                                   | resolved automatically; you will     |
|                                   | have to resolve it interactively.    |
|                                   |  In the above example, resolution is |
|                                   | achieved by deleting point A.        |
|                                   |                                      |
|                                   | ![](o342384.png){#f342384            |
|                                   | .hgdalloutputslinkedgeomediatemplate |
|                                   | height="103" width="483" vspace="0"  |
|                                   | hspace="0" align="bottom"            |
|                                   | border="0"}                          |
+-----------------------------------+--------------------------------------+
:::

[![](arrowright.gif){#i343920 .expandicon border="0"}Null
geometry](javascript:toggleBlock('343920') "Null Geometry"){#h343920
.expandingblocktemplate target="_self"}

::: {#d343920 .expandingblock style="display:none"}
  -------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Description**            Null Geometry refers to those features that have Null for their geometry.  Note that a feature with null geometry is not invalid in GeoMedia and is not detected by GeoMedia Professional Validate Geometry.
  **Related Anomalies**      None
  **Detection**              Feature.  The anomaly geometry is null.
  **Parameter**              None
  **Automatic Correction**   The features are deleted.
  -------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

[![](arrowright.gif){#i343921 .expandicon border="0"}Superfluous
geometry
component](javascript:toggleBlock('343921') "Superfluous Geometry Component"){#h343921
.expandingblocktemplate target="_self"}

::: {#d343921 .expandingblock style="display:none"}
  -------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Description**            Superfluous Geometry refers to those instances where the geometry of a feature contains a component that is not needed to portray the feature.  Included in Superfluous Geometry are zero length arcs and composites or collections with only one component.
  **Related Anomalies**      Zero length line.  A feature composed only of a zero-length arc is detected as a zero-length line anomaly rather than a zero-length arc.   Correction of the zero-length arc requires the removal of the geometric component.  In the case of a feature composed of only a zero-length arc, removal of the component results in a feature without geometry.  Therefore, this case is identified as a zero-length line and is resolved as such.
  **Detection**              The geometry of the component that is superfluous.
  **Parameter**              None
  **Automatic Correction**   The superfluous component is either removed or simplified.
  -------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

[![](arrowright.gif){#i343922 .expandicon border="0"}Fragmented
geometry](javascript:toggleBlock('343922') "Fragmented Geometry"){#h343922
.expandingblocktemplate target="_self"}

::: {#d343922 .expandingblock style="display:none"}
  -------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Description**            Fragmented Geometry refers to features whose geometry type is a collection.  The collection can be any combination of the GeoMedia geometry types.  The components of the collection do not need to be contiguous.
  **Related Anomalies**      None
  **Detection**              Feature and its geometry (the points, line strings, and/or boundaries).
  **Parameter**              None
  **Automatic Correction**   An automatic correction is available for those feature recordsets with an auto-number key field.   If the recordset has a key field or fields other than auto-number, no automatic resolution is available.  New records are created for each separate geometry in the collection.  Optionally, the original record can be kept and used as one of the new features created.  The attribute values for the new records are copied from the original record and a geometry is created that corresponds to one of the distinct elements in the collection.  If the original record is kept, its geometry is modified to correspond to one of the geometry components.  For attributes that are unique (text), a sequential number is appended to the original text so that each value is unique.  For example, there may be an attribute **Name** on a feature class **States**.  If an instance of **States** has a **Name** attribute of **Hawaii** and has five distinct geometries, the **Name** attribute will have values of **Hawaii1**, **Hawaii2**, etc. for the new features created.  For those recordsets with unique fields that cannot be resolved using the above method, no automatic correction is available.
  -------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

[![](arrowright.gif){#i343923 .expandicon border="0"}Duplicate
Feature](javascript:toggleBlock('343923') "Duplicate Feature"){#h343923
.expandingblocktemplate target="_self"}

::: {#d343923 .expandingblock style="display:none"}
+-----------------------------------+----------------------------------------------------+
| **Description**                   | Duplicate Feature refers to two features whose     |
|                                   | attributes match and whose geometries are either   |
|                                   | identical or have similar size, shape, and         |
|                                   | location within a specified tolerance.  The        |
|                                   | example below illustrates two line features and    |
|                                   | two area features that have geometries that do not |
|                                   | match but which are still considered duplicates.   |
|                                   |                                                    |
|                                   | ![](o342385.png){#f342385                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="319"  |
|                                   | width="516" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
|                                   |                                                    |
|                                   | Although the two line and area geometries above    |
|                                   | don?t match exactly, they have similar size,       |
|                                   | shape, and location, and may be considered         |
|                                   | duplicates.   Determination of whether two         |
|                                   | features are duplicates can be made by creating    |
|                                   | zones around the features and analyzing the        |
|                                   | spatial relationship of the two zones to one       |
|                                   | another.   The picture below shows the lines above |
|                                   | with buffer zones around each of them.             |
|                                   |                                                    |
|                                   | ![](o342386.png){#f342386                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="343"  |
|                                   | width="419" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
|                                   |                                                    |
|                                   | If the two lines were identical, the two buffers   |
|                                   | created would also be identical.  Note that the    |
|                                   | union and intersection of two areas that are       |
|                                   | identical are equal.  As the two areas are moved   |
|                                   | farther and farther apart, the area of the union   |
|                                   | increases while the area of the intersection       |
|                                   | decreases.  The ratio of the area of the           |
|                                   | intersection to the area of the union decreases to |
|                                   | 0 where there is no overlap between the two        |
|                                   | buffers.  This ratio provides a value to the       |
|                                   | degree of how close the geometries of two features |
|                                   | match.  A value of 1 meaning the two features are  |
|                                   | identical to 0 where there is no degree of         |
|                                   | similarity.  Showing this ratio as a percentage,   |
|                                   | the degree of similarity between the geometries of |
|                                   | feature A and feature B can be given by:           |
|                                   |                                                    |
|                                   | 0 \< (BufferA Intersection BufferB) / (BufferA     |
|                                   | Union BufferB) x 100% \< 100                       |
|                                   |                                                    |
|                                   | The picture below illustrates this ratio for our   |
|                                   | example.  The area filled in green                 |
|                                   | ![](o342387.png){#f342387                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="18"   |
|                                   | width="37" vspace="0" hspace="0" align="bottom"    |
|                                   | border="0"}   shows the union of the two buffer    |
|                                   | zones.  The area outlined in orange                |
|                                   | ![](o342388.png){#f342388                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="18"   |
|                                   | width="37" vspace="0" hspace="0" align="bottom"    |
|                                   | border="0"} shows the intersection.  The           |
|                                   | approximate value for the ratio of the area of the |
|                                   | intersection to the area of the union is about     |
|                                   | 0.50 or 50%.  If it was specified that all         |
|                                   | features that produce a value of 50% or greater    |
|                                   | are duplicates then these features would be        |
|                                   | candidate duplicates.                              |
|                                   |                                                    |
|                                   | ![](o342389.png){#f342389                          |
|                                   | .hgdalloutputslinkedgeomediatemplate height="345"  |
|                                   | width="246" vspace="0" hspace="0" align="bottom"   |
|                                   | border="0"}                                        |
|                                   |                                                    |
|                                   | It should be noted that the algorithm above is a   |
|                                   | two-dimensional algorithm.  The z coordinate       |
|                                   | values have no impact on the results of the        |
|                                   | algorithm.                                         |
|                                   |                                                    |
|                                   | ![light_bulb_icon](light_bulb_icon.png){#f769381   |
|                                   | .sgialloutputslinkedimaginetemplate height="40"    |
|                                   | width="40" vspace="0" hspace="0" align="bottom"    |
|                                   | border="0"} Duplicate feature processing is        |
|                                   | mathematically intensive and requires comparison   |
|                                   | of the geometry of each feature with the geometry  |
|                                   | of all other features in the dataset.  This is     |
|                                   | unique to geometry validation, as other anomalies  |
|                                   | require only the examination of each individual    |
|                                   | feature\'s geometry and no comparison to other     |
|                                   | features\' geometry.\                              |
+-----------------------------------+----------------------------------------------------+
| **Related Anomalies**             | None                                               |
+-----------------------------------+----------------------------------------------------+
| **Detection**                     | Feature and its duplicates ? the geometry of the   |
|                                   | original feature and the geometry of all the       |
|                                   | duplicates.                                        |
+-----------------------------------+----------------------------------------------------+
| **Parameter**                     | **Mode**                                           |
|                                   |                                                    |
|                                   | **Exact duplicate** - Features must have the exact |
|                                   | same geometry (i.e. same geometry type, number of  |
|                                   | vertices, and each vertex of the duplicate feature |
|                                   | must have an exact match in the feature being      |
|                                   | checked including the Z coordinate values).        |
|                                   |                                                    |
|                                   | **Near duplicate** - Features can be within a      |
|                                   | tolerance specified by the **Buffer distance** and |
|                                   | **Certainty level** values.                        |
|                                   |                                                    |
|                                   | **Check attribute** - If **Yes** is selected, all  |
|                                   | attributes must match and all fields with the      |
|                                   | exception of key fields, geometry fields, and      |
|                                   | fields with unique indexes must have the exact     |
|                                   | same values for features to be considered          |
|                                   | duplicates.  If **No** is unselected, attributes   |
|                                   | are not checked; only the geometry is processed.   |
+-----------------------------------+----------------------------------------------------+
| **Automatic Correction**          | The duplicate features are deleted.  The original  |
|                                   | feature (first in) is kept and all others are      |
|                                   | deleted.  If more than two features are involved   |
|                                   | in being duplicates, all of the features must be   |
|                                   | duplicates of each other for automatic resolution  |
|                                   | to take place.  For example, if feature A is a     |
|                                   | duplicate of feature B and feature C is a          |
|                                   | duplicate of feature B but not of feature A,       |
|                                   | automatic resolution does not take place.  These   |
|                                   | situations can be resolved interactively.          |
|                                   |                                                    |
|                                   | ![light_bulb_icon](light_bulb_icon.png){#f769381_1 |
|                                   | .sgialloutputslinkedimaginetemplate height="40"    |
|                                   | width="40" vspace="0" hspace="0" align="bottom"    |
|                                   | border="0"}                                        |
|                                   |                                                    |
|                                   | The features must have geometry of the same        |
|                                   | delineation for them to be duplicates.             |
|                                   |                                                    |
|                                   | A polyline that closes on itself cannot be a       |
|                                   | duplicate of a polygon that has the same exact     |
|                                   | vertices.                                          |
|                                   |                                                    |
|                                   | For features to be considered exact duplicates,    |
|                                   | they must have the exact same geometry (i.e. same  |
|                                   | geometry type, number of vertices, and each vertex |
|                                   | of the duplicate feature must have an exact match  |
|                                   | in the feature being checked including the Z       |
|                                   | coordinate values).                                |
|                                   |                                                    |
|                                   | For area features with holes, the holes have no    |
|                                   | affect on whether two areas are near duplicates.   |
|                                   |  The algorithm only processes the outer boundary.  |
|                                   |  For exact duplicates, there must be a match       |
|                                   | between every boundary of the area (i.e. same      |
|                                   | number of holes and each hole must have an exact   |
|                                   | match as defined by exact duplicate).              |
|                                   |                                                    |
|                                   | For points to be considered duplicates, one point  |
|                                   | only need be within the specified buffer distance  |
|                                   | of another for it to be considered a duplicate     |
|                                   | (i.e. no calculation of the overlap between the    |
|                                   | zones is required).  The certainty value for point |
|                                   | being a duplicate of another is either 0 (not      |
|                                   | within buffer distance) or 100 (within buffer      |
|                                   | distance).                                         |
|                                   |                                                    |
|                                   | The attribute check is performed optionally.       |
|                                   |  Either all attributes must match for a feature to |
|                                   | be considered duplicates or no attributes are      |
|                                   | checked, in which case only the geometry is        |
|                                   | processed.  When attributes are checked, all       |
|                                   | fields with the exception of key fields and        |
|                                   | geometry fields must have the exact same values.   |
+-----------------------------------+----------------------------------------------------+
:::

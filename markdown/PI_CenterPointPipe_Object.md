# CenterPointPipe Object

### Description

The **CenterPointPipe** object is designed to satisfy the following
detailed requirements:

- Calculates center points for geometries in the input recordset; this
  then determines the locations to which to place labels.

Note that the **CenterPointPipe** is only one component in the overall
labeling system. Other components include:

- New Label Command - Allows user to create a new label in the GeoMedia
  GUI.
- GraphicsTextPipe - Allows content and layout properties of the label
  to be set on the input recordset.

The following table lists (based on *gdbSubtype*) the types of
processing performed by the **CenterPointPipe** to calculate a given
center point and to also output **OrientedPointGeometries** with
orientation based on the input geometry.

\

+-----------------------------------+-----------------------------------+
| **gdbSubtype\**                   | **Processing Description\**       |
+-----------------------------------+-----------------------------------+
| *gdbPoint*\                       | (**PointGeometries** and          |
|                                   | **OrientedPointGeometries**)      |
|                                   | Finds origin of point (centermost |
|                                   | point if collection). The         |
|                                   | following rules are used:\        |
|                                   |                                   |
|                                   | - If input is a                   |
|                                   |   **PointGeometry**, the          |
|                                   |   orientation is set to 0.\       |
|                                   | - If input is an                  |
|                                   |   **OrientedPointGeometry**, the  |
|                                   |   orientation of the input        |
|                                   |   **OrientedPointGeometry** is    |
|                                   |   passed through to the output.\  |
|                                   | - If input is a collection, the   |
|                                   |   previous rules are applied to   |
|                                   |   the centermost point in the     |
|                                   |   collection.\                    |
+-----------------------------------+-----------------------------------+
| *gdbLinear*\                      | (**LineGeometries**,              |
|                                   | **PolylineGeometries**,           |
|                                   | **ArcGeometries**, and            |
|                                   | **CompositePolylineGeometries**)  |
|                                   | Finds midpoint of line along line |
|                                   | (longest line if collection). The |
|                                   | following rules are used to       |
|                                   | define the orientation:\          |
|                                   |                                   |
|                                   | - If input is a single element -- |
|                                   |   Calculates angle of the         |
|                                   |   imaginary line between the      |
|                                   |   start point and endpoint of the |
|                                   |   geometry. Also calculates the   |
|                                   |   angle of the segment at the     |
|                                   |   midpoint. Of these two angles,  |
|                                   |   selects the one that minimizes  |
|                                   |   the sum of the absolute value   |
|                                   |   of the errors. Then, if         |
|                                   |   necessary, adds PI in such a    |
|                                   |   manner that the label is always |
|                                   |   oriented upright.\              |
|                                   | - If input is a collection -- The |
|                                   |   previous rules are applied to   |
|                                   |   the longest linear element in   |
|                                   |   the collection.\                |
+-----------------------------------+-----------------------------------+
| *gdbAreal*\                       | (**PolygonGeometries**,           |
|                                   | **BoundaryGeometries**,           |
|                                   | **CompositePolygonGeometries**,   |
|                                   | and **RectangleGeometries**)      |
|                                   | Finds centroid of area or closest |
|                                   | point to centroid within area     |
|                                   | (largest area if collection).     |
|                                   | Note that for                     |
|                                   | **BoundaryGeometries**, the       |
|                                   | **HolesCollection** is taken into |
|                                   | account when calculating the      |
|                                   | centroid; that is, the centroid   |
|                                   | is never placed in a hole. The    |
|                                   | following rules are used to       |
|                                   | define the orientation:\          |
|                                   |                                   |
|                                   | - If input is a single area --    |
|                                   |   Positioned at the centroid and  |
|                                   |   oriented at the same angle as   |
|                                   |   the longest segment of the      |
|                                   |   area.\                          |
|                                   | - If input is a collection -- The |
|                                   |   orientation is defined as       |
|                                   |   described above using the       |
|                                   |   longest segment of the largest  |
|                                   |   area.\                          |
|                                   |                                   |
|                                   | In both of these cases, the       |
|                                   | \"longest segment\" will be       |
|                                   | calculated after merging          |
|                                   | contiguous edges of the boundary  |
|                                   | geometries that share the         |
|                                   | \"same\" angle to determine the   |
|                                   | longest apparent edge. This       |
|                                   | thinning of extraneous co-linear  |
|                                   | vertices will result in the       |
|                                   | selection of the \"longest        |
|                                   | segment\" that is closer to what  |
|                                   | the user would expect without a   |
|                                   | detailed examination of the       |
|                                   | actual vertices. The criterion to |
|                                   | be used to determine if two       |
|                                   | segments are at the \"same\"      |
|                                   | angle is the algorithm used to    |
|                                   | determine co-linearity in the     |
|                                   | GeoMath library. Roughly, this    |
|                                   | algorithm is that they are        |
|                                   | co-linear if the cross products   |
|                                   | of the segments (treated as       |
|                                   | vectors) are 0, or if non-zero,   |
|                                   | the difference between the actual |
|                                   | vector endpoint and the projected |
|                                   | endpoint is less than 1 cm. In    |
|                                   | other words, they are at the same |
|                                   | angle if the endpoint is within 1 |
|                                   | cm of being co-linear.\           |
+-----------------------------------+-----------------------------------+
| *gdbGraphicsText*\                | (**TextPointGeometries**) Finds   |
|                                   | origin of point (centermost point |
|                                   | if collection). The following     |
|                                   | rules are used:\                  |
|                                   |                                   |
|                                   | - If input is a                   |
|                                   |   TextPointGeometry, the          |
|                                   |   orientation is passed through   |
|                                   |   to the output.\                 |
|                                   | - If input is a collection, the   |
|                                   |   previous rule is applied to the |
|                                   |   centermost text point in the    |
|                                   |   collection.\                    |
+-----------------------------------+-----------------------------------+
| *gdbCoverage*\                    | (**RasterGeometries**) Finds      |
|                                   | centroid of bounding area of      |
|                                   | coverage or closest point to      |
|                                   | centroid within area (largest     |
|                                   | area if collection). The          |
|                                   | orientation is set to 0.\         |
|                                   | \                                 |
+-----------------------------------+-----------------------------------+
| *gdbAnySpatial*\                  | (Any combination of point,        |
|                                   | linear, or areal geometries) The  |
|                                   | following rules are used:\        |
|                                   |                                   |
|                                   | - If field contains only areal    |
|                                   |   geometries, follows same        |
|                                   |   technique as preceding          |
|                                   |   *gdbAreal* processing.\         |
|                                   | - Else if field contains only     |
|                                   |   linear geometries, follows same |
|                                   |   technique as preceding          |
|                                   |   *gdbLinear* processing.\        |
|                                   | - Else if field contains only     |
|                                   |   point geometries, follows same  |
|                                   |   technique as preceding          |
|                                   |   *gdbPoint* processing.\         |
|                                   | - Else if field contains only     |
|                                   |   raster geometries, follows same |
|                                   |   technique as preceding          |
|                                   |   *gdbCoverage* processing.\      |
|                                   | - Else if field contains mixture  |
|                                   |   type geometries, use the rules  |
|                                   |   described above. The largest    |
|                                   |   area applied first, the largest |
|                                   |   linear element applied second,  |
|                                   |   and then the point element.     |
|                                   |   Otherwise set the orientation   |
|                                   |   angle to 0.\                    |
+-----------------------------------+-----------------------------------+

### Remarks

The **CenterPointPipe** object retains all original fields in the input
recordset. When it creates an output recordset, the field designated by
the **OutputGeometryFieldName** property is appended. This field
contains the new center point geometries.

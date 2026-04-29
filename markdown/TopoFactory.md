# TopoFactory

The[ TopoFactory ]{style="font-weight: bold;"}object builds a TopoSystem
object, that is, it finds topological primitives formed by the input
data and calculated the topological relations between them.

[Typelib:]{style="font-weight: bold;"} GTPS  
[ProgID:]{style="font-weight: bold;"} GeoMedia.TopoFactory

+------------------------------------+----------------------+---------+
| Properties:                        |                      |         |
+------------------------------------+----------------------+---------+
| EnableTopoChains                   | Boolean              | r/w     |
+------------------------------------+----------------------+---------+

 

+--------------------------------+-----------------------+
| Methods:                       |                       |
+--------------------------------+-----------------------+
| AddGeometryBlob                | \[in\] Variant blob   |
+--------------------------------+-----------------------+
| AddGeometryByVertices          | \[in\] Long           |
|                                | num_verts,\           |
|                                | \[in\] Variant        |
|                                | vertices              |
+--------------------------------+-----------------------+
| BeginInputFeature              |                       |
+--------------------------------+-----------------------+
| BeginInputGroup                |                       |
+--------------------------------+-----------------------+
| Build                          | \[in\] Double         |
|                                | tolerance,\           |
|                                | \[in\] Long           |
|                                | max_num_iterations,\  |
|                                | \[in\] Long           |
|                                | num_iterations,\      |
|                                | \[in\] Long           |
|                                | num_test_iterations   |
+--------------------------------+-----------------------+
| ClearAll                       |                       |
+--------------------------------+-----------------------+
| EndInputFeature                |                       |
+--------------------------------+-----------------------+
| EndInputGroup                  |                       |
+--------------------------------+-----------------------+
| GetGroupBox                    | \[in\] Long           |
|                                | group_ind,\           |
|                                | \[out\] Double xmin,\ |
|                                | \[out\] Double ymin,\ |
|                                | \[out\] Double xmax,\ |
|                                | \[out\] Double ymax   |
+--------------------------------+-----------------------+
| GetLastInputGeometryBox        | \[out\] Double xmin,\ |
|                                | \[out\] Double ymin,\ |
|                                | \[out\] Double xmax,\ |
|                                | \[out\] Double ymax   |
+--------------------------------+-----------------------+
| GetMergedGeometryBlob          | \[in\] Double         |
|                                | tolerance,\           |
|                                | \[in\] Long           |
|                                | max_num_iterations,\  |
|                                | \[out\] Long          |
|                                | num_iterations,\      |
|                                | \[out\] Long          |
|                                | num_test_iterations,\ |
|                                | \[out\] Variant       |
|                                | geometry_blob         |
+--------------------------------+-----------------------+
| GetSpatialRelations            | \[in\] Long           |
|                                | first_group_ind,\     |
|                                | \[in\] Long           |
|                                | second_group_ind,\    |
|                                | \[in\] Long           |
|                                | operator,\            |
|                                | \[in\] Double         |
|                                | tolerance             |
+--------------------------------+-----------------------+
| SetGroupBoxFilter              | \[in\] Long           |
|                                | group_ind,\           |
|                                | \[in\] Double xleft,\ |
|                                | \[in\] Double         |
|                                | ybottom,\             |
|                                | \[in\] Double         |
|                                | xright,\              |
|                                | \[in\] Double ytop,   |
+--------------------------------+-----------------------+

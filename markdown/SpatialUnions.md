# SpatialUnions

The[ SpatialUnions ]{style="font-weight: bold;"}object is a set of
groups of spatially related features to be merged, whose original
topology satisfied a given spatial operator. It is a result produced by
the [GetSpatialUnions]{style="font-weight: bold;"} method of the
[TopoSystem]{style="font-weight: bold;"} object.

[Typelib:]{style="font-weight: bold;"} GTPS
[ProgID:]{style="font-weight: bold;"} n/a

+--------------------------------+-----------------------------+---+
| Properties:                    |                             |   |
+--------------------------------+-----------------------------+---+
| Count                          | Long                        | r |
+--------------------------------+-----------------------------+---+
| EOF                            | Variant_Bool                | r |
+--------------------------------+-----------------------------+---+
| FeatureCount                   | Long                        | r |
+--------------------------------+-----------------------------+---+
| GeometryBlob                   | Variant                     | r |
+--------------------------------+-----------------------------+---+

 

+-----------------------------+-----------------+
| Methods:                    |                 |
+-----------------------------+-----------------+
| GetFeatureID                | \[in\] Long     |
|                             | index           |
+-----------------------------+-----------------+
| GetSpatialUnions            | \[in\] Long     |
|                             | group_ind,\     |
|                             | \[in\] Long     |
|                             | merge_condition |
+-----------------------------+-----------------+
| MoveFirst                   |                 |
+-----------------------------+-----------------+
| MoveNext                    |                 |
+-----------------------------+-----------------+

# AggregationPipe

[AggregationPipe]{style="font-weight: bold;"} is a pipe object that
aggregates functional attributes from an input detail recordset to
features in an input recordset.

[Typelib: ]{style="font-weight: bold;"}PDBPipe [ProgID:
]{style="font-weight: bold;"}GeoMedia.AggregationPipe

+------------------------------------+---------------------------+-----+
| Properties:                        |                           |     |
+------------------------------------+---------------------------+-----+
| DetailGeometryFieldName            | Variant                   | r/w |
+------------------------------------+---------------------------+-----+
| DetailJoinFieldNames               | Variant                   | r/w |
+------------------------------------+---------------------------+-----+
| DetailRecordset                    | GRecordset                | r/w |
+------------------------------------+---------------------------+-----+
| Distance                           | Double                    | r/w |
+------------------------------------+---------------------------+-----+
| InputGeometryFieldName             | Variant                   | r/w |
+------------------------------------+---------------------------+-----+
| InputJoinFieldNames                | Variant                   | r/w |
+------------------------------------+---------------------------+-----+
| InputRecordset                     | GRecordset                | r/w |
+------------------------------------+---------------------------+-----+
| OutputFunctionalAttributes         | FunctionalAttributes      | r   |
+------------------------------------+---------------------------+-----+
| OutputRecordset                    | GRecordset                | r   |
+------------------------------------+---------------------------+-----+
| ResolutionOperator                 | Long                      | r/w |
+------------------------------------+---------------------------+-----+
| SpatialOperator                    | Long                      | r/w |
+------------------------------------+---------------------------+-----+

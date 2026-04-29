# SpatialFilterPipe

[SpatialFilterPipe]{style="font-weight: bold;"} is a pipe object that
filters the input recordset based on the recordset's geometry's
relationship to the spatial filter values.

[Typelib: ]{style="font-weight: bold;"}PDBPipe   [ProgID:
]{style="font-weight: bold;"}GeoMedia.SpatialFilterPipe

+--------------------------------------+---------------------+-----+
| Properties:                          |                     |     |
+--------------------------------------+---------------------+-----+
| InputGeometryFieldName               | String              | r/w |
+--------------------------------------+---------------------+-----+
| InputRecordset                       | GRecordset          | r/w |
+--------------------------------------+---------------------+-----+
| OutputRecordset                      | GRecordset          | r   |
+--------------------------------------+---------------------+-----+
| SpatialFilter                        | Variant             | r/w |
+--------------------------------------+---------------------+-----+
| SpatialOperator                      | Long                | r/w |
+--------------------------------------+---------------------+-----+

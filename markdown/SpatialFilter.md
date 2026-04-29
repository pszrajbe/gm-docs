# SpatialFilter

The [SpatialFilter]{style="font-weight: bold;"} object stores geometry
that can be used as a filter in a database query. The geometry serves as
a spatial "where" clause in a database query by filtering out records
that do not match the criteria (e.g. only parcels inside the city
boundary). The SpatialFilter is applied as a property of the
[OriginatingPipe]{style="font-weight: bold;"} or using the
[GDatabase.OpenRecordset]{style="font-weight: bold;"} method.

[Typelib:]{style="font-weight: bold;"}
PClient    [ProgID:]{style="font-weight: bold;"} GeoMedia.SpatialFilter

+--------------------------------+-----------------------+-----+
| Properties:                    |                       |     |
+--------------------------------+-----------------------+-----+
| Geometry                       | Object                | r/w |
+--------------------------------+-----------------------+-----+
| Name                           | String                | r/w |
+--------------------------------+-----------------------+-----+
| Operator                       | Integer               | r/w |
+--------------------------------+-----------------------+-----+

[Related Topics]{style="font-weight: bold;"}:

[OriginatingPipe](OriginatingPipe.htm)

[GDatabase](GDatabase.htm)

# SpatialFilter / SpatialFilters

The **SpatialFilter** object stores geometry that can be used as a
filter in a database query. The geometry serves as a spatial "where"
clause in a database query by filtering out records that do not match
the criteria (e.g. only parcels inside the city boundary). The
SpatialFilter is applied as a property of the **OriginatingPipe** or
using the **GDatabase.OpenRecordset** method.

**Typelib:** PClient    **ProgID:** GeoMedia.SpatialFilter

+---------------------------------+---------------------+-----+
| Properties:                     |                     |     |
+---------------------------------+---------------------+-----+
| Geometry                        | Object              | r/w |
+---------------------------------+---------------------+-----+
| Name                            | String              | r/w |
+---------------------------------+---------------------+-----+
| Operator                        | Integer             | r/w |
+---------------------------------+---------------------+-----+

**SpatialFilters** object is a collection of SpatialFilter objects.

**Typelib:** PClient    **ProgID:** GeoMedia.SpatialFilters

+-----------------------------------+----------------------+-----+
| Properties:                       |                      |     |
+-----------------------------------+----------------------+-----+
| Count                             | Long                 | r   |
+-----------------------------------+----------------------+-----+
| Default                           | Object               | r/w |
+-----------------------------------+----------------------+-----+

 

+:------------------+--------------------+
| Methods:          |                    |
+-------------------+--------------------+
| Append            | \[in\] Object      |
|                   | SpatialFilter      |
+-------------------+--------------------+
| Item              | \[in\] Variant     |
|                   | Index,\            |
|                   | \[out\] Object     |
|                   | NamedSpatialFilter |
+-------------------+--------------------+
| Remove            | \[in\] Variant     |
|                   | Index,\            |
|                   | \[out, retval\]    |
|                   | SpatialFilter      |
|                   | Object ReturnValue |
+-------------------+--------------------+

 

[Related Topics:]{style="font-weight: bold;"}

[GDatabase](GDatabase.htm)

[OriginatingPipe](OriginatingPipe.htm)

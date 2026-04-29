# GRecordset / GRecordsets

[GRecordset]{style="font-weight: bold;"} object contains all database
records that meet a specified criterion.

[Typelib:]{style="font-weight: bold;"} PClient    
[ProgID:]{style="font-weight: bold;"} GeoMedia.GRecordset

+--------------------------------+------------------------+-----+
| Properties:                    |                        |     |
+--------------------------------+------------------------+-----+
| BOF                            | Boolean                | r   |
+--------------------------------+------------------------+-----+
| Bookmark                       | Safearray              | r/w |
+--------------------------------+------------------------+-----+
| Bookmarkable                   | Boolean                | r   |
+--------------------------------+------------------------+-----+
| EditMode                       | Integer                | r   |
+--------------------------------+------------------------+-----+
| EOF                            | Boolean                | r   |
+--------------------------------+------------------------+-----+
| GFields                        | Object                 | r   |
+--------------------------------+------------------------+-----+
| LastModified                   | Safearray              | r/w |
+--------------------------------+------------------------+-----+
| Name                           | String                 | r   |
+--------------------------------+------------------------+-----+
| RecordCount                    | Long                   | r   |
+--------------------------------+------------------------+-----+
| Type                           | Integer                | r   |
+--------------------------------+------------------------+-----+
| Updatable                      | Boolean                | r   |
+--------------------------------+------------------------+-----+

 

+-----------------------+------------------------+
| Methods:              |                        |
+-----------------------+------------------------+
| AddNew                |                        |
+-----------------------+------------------------+
| CancelUpdate          |                        |
+-----------------------+------------------------+
| Close                 |                        |
+-----------------------+------------------------+
| Delete                |                        |
+-----------------------+------------------------+
| Edit                  |                        |
+-----------------------+------------------------+
| GetExtension          | \[in\] String name,\   |
|                       | \[out\] Object         |
|                       | ppGExtension           |
+-----------------------+------------------------+
| GetRows               | \[in\]Variant Rows,\   |
|                       | \[out,retval\] Variant |
|                       | pvar                   |
+-----------------------+------------------------+
| Move                  | \[in\]long Rows,\      |
|                       | \[in,optional\]Variant |
|                       | StrtBkmrk              |
+-----------------------+------------------------+
| MoveFirst             |                        |
+-----------------------+------------------------+
| MoveLast              |                        |
+-----------------------+------------------------+
| MoveNext              |                        |
+-----------------------+------------------------+
| MovePrevious          |                        |
+-----------------------+------------------------+
| Update                |                        |
+-----------------------+------------------------+

 

[GRecordsets]{style="font-weight: bold;"} is a collection of GRecordset
objects

  ------------- ------ ---
  Properties:           
  Count         Long   r
  ------------- ------ ---

Valid input string values for the Extension Name argument in the
Recordset.GetExtension method are:

Name

Notification

ExtendedPropertySet

OriginatingPipe

SpatialQueryPipe

AttributeFilterPipe

CSSTransformPipe

SortPipe

CenterPointPipe

EquijoinPipe

GraphicsTextPipe

MovePipe

SchemaProjectPipe

SpatialFilterPipe

SpatialDifferencePipe

AddressGeocodePipe

CoordGeocodePipe

Errors

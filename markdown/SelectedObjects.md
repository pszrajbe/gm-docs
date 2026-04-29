# SelectedObjects

The **SelectedObjects** component is a collection of all features
currently selected in the Geoworkspace. This is a heterogeneous
collection that consists of all features selected in either the
MapWindow or the DataWindow. It can include the following four objects
in its collection: RecordsetObject, RecordObject, GeometryObject and
RasterObject.

**Typelib:** PClient    **ProgID:**GeoMedia.DocSelectedObjects

+-------------------------------------------+---------------+----------+
| **Properties:**                           |               |          |
+-------------------------------------------+---------------+----------+
| Count                                     | Long          | r        |
+-------------------------------------------+---------------+----------+
| NumOfGeometryObjects                      | Long          | r        |
+-------------------------------------------+---------------+----------+
| NumOfRasterObjects                        | Long          | r        |
+-------------------------------------------+---------------+----------+
| NumOfRecordObjects                        | Long          | r        |
+-------------------------------------------+---------------+----------+
| NumOfRecordsetObjects                     | Long          | r        |
+-------------------------------------------+---------------+----------+
| Parent                                    | Object        | r/w      |
+-------------------------------------------+---------------+----------+
| RowCount                                  | Long          | r        |
+-------------------------------------------+---------------+----------+

 

+---------------------------------+-------------+
| **Methods:**                    |             |
+---------------------------------+-------------+
| Add                             | \[in\]      |
|                                 | Object      |
|                                 | pGMObject   |
+---------------------------------+-------------+
| AddRecordsetObject              | \[in\]      |
|                                 | Object      |
|                                 | pRecordset  |
+---------------------------------+-------------+
| Clear                           |             |
+---------------------------------+-------------+
| IsMember                        | \[in\]      |
|                                 | Object      |
|                                 | pGMObject,\ |
|                                 | \[out\]     |
|                                 | Boolean     |
|                                 | pMember     |
+---------------------------------+-------------+
| Item                            | \[in\]      |
|                                 | Variant     |
|                                 | Index,\     |
|                                 | \[out\]     |
|                                 | Object      |
|                                 | pGMObject   |
+---------------------------------+-------------+
| Remove                          | \[in\]      |
|                                 | Object      |
|                                 | pGMObject   |
+---------------------------------+-------------+

[Related Topics:]{style="font-weight: bold;"}

[RecordsetObject](RecordsetObject.htm)

[RecordObject](RecordObject.htm)

[GeometryObject](GeometryObject.htm)

[RasterObject](RasterObject.htm)

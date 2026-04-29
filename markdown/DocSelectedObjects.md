# DocSelectedObjects

The **DocSelectedObjects** object represents a collection of all
GMObjects currently in the select set of the **Document** object. This
collection is accessible through the **Document**.**SelectedObjects**
property.

**Typelib:** PClient  **ProgID:** GeoMedia.DocSelectedObjects

+-------------------------------------------+---------------+----------+
| Properties:                               |               |          |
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
| ObjectView                                | Object        | r        |
+-------------------------------------------+---------------+----------+
| Parent                                    | Object        | r/w      |
+-------------------------------------------+---------------+----------+
| RowCount                                  | Long          | r        |
+-------------------------------------------+---------------+----------+

 

+---------------------------------+-------------+
| Methods:                        |             |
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

 

+--------------------+---------------------------+
| Events:            |                           |
+--------------------+---------------------------+
| AddObject          | \[in\] Object obj         |
+--------------------+---------------------------+
| AfterAddObject     | \[in\] Object obj,        |
|                    |                           |
|                    | \[in\] Boolean pvbCancel  |
+--------------------+---------------------------+
| AfterClearObjects  | \[in\] Boolean pvbCancel  |
+--------------------+---------------------------+
| AfterRemoveObject  | \[in\] Object obj,        |
|                    |                           |
|                    | \[in\] Boolean pvbCancel  |
+--------------------+---------------------------+
| BeforeAddObject    | \[in\] Object obj,        |
|                    |                           |
|                    | \[out\] Boolean pvbCancel |
+--------------------+---------------------------+
| BeforeClearObjects | \[out\] Boolean pvbCancel |
+--------------------+---------------------------+
| BeforeRemoveObject | \[in\] Object obj,        |
|                    |                           |
|                    | \[out\] Boolean pvbCancel |
+--------------------+---------------------------+
| ClearObjects       |                           |
+--------------------+---------------------------+
| RemoveObject       | \[in\] Object obj         |
+--------------------+---------------------------+

 

[Related Topics:]{style="font-weight: bold;"}

[RecordsetObject](RecordsetObject.htm)

[RecordObject](RecordObject.htm)

[GeometryObject](GeometryObject.htm)

[RasterObject](RasterObject.htm)

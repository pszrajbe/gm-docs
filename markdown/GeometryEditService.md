# GeometryEditService

**GeometryEditService** supports various geometry edit operations.

**Typelib:** PClient  **ProgID:** GeoMedia.GeometryEditService

+-------------------------------------+--------------------+-----+
| **Properties:**                     |                    |     |
+-------------------------------------+--------------------+-----+
| GeometryCount                       | Long               | r   |
+-------------------------------------+--------------------+-----+
| MapView                             | Object             | r/w |
+-------------------------------------+--------------------+-----+
| ZValueMode                          | Enum               | r/w |
+-------------------------------------+--------------------+-----+

 

+------------------------------+-----------------+
| Methods:                     |                 |
+------------------------------+-----------------+
| AddMapView                   | \[in\] Object   |
|                              | MapView         |
+------------------------------+-----------------+
| AppendGeometry               | \[in\] Object   |
|                              | geometry,\      |
|                              | \[in\] Object   |
|                              | geometryStyle,\ |
|                              | \[optional,     |
|                              | in\] Variant    |
|                              | keyptStyle,\    |
|                              | \[retval, out\] |
|                              | Long index      |
+------------------------------+-----------------+
| BeginMove                    | \[in\] Point    |
|                              | object point    |
+------------------------------+-----------------+
| BeginRotate                  | \[in\] Point    |
|                              | object point,\  |
|                              | \[in\] Point    |
|                              | object origin   |
+------------------------------+-----------------+
| CancelMove                   |                 |
+------------------------------+-----------------+
| CancelRotate                 |                 |
+------------------------------+-----------------+
| DeleteSelectedVertices       | \[in\] Variant  |
|                              | item            |
+------------------------------+-----------------+
| DeleteVertex                 | \[in\] Variant  |
|                              | item,\          |
|                              | \[in\] Long     |
|                              | vertex          |
+------------------------------+-----------------+
| EndMove                      | \[in\] Object   |
|                              | point           |
+------------------------------+-----------------+
| EndRotate                    | \[in\] Object   |
|                              | point           |
+------------------------------+-----------------+
| GetGeometry                  | \[in\] Long     |
|                              | index,\         |
|                              | \[out, retval\] |
|                              | Object geometry |
+------------------------------+-----------------+
| InsertVertexAfter            | \[in\] Variant  |
|                              | Item,\          |
|                              | \[in\] Long     |
|                              | vertex,\        |
|                              | \[in\] Point    |
|                              | object point    |
+------------------------------+-----------------+
| InsertVertexBefore           | \[in\] Variant  |
|                              | Item,\          |
|                              | \[in\] Long     |
|                              | vertex,\        |
|                              | \[in\] Point    |
|                              | object point    |
+------------------------------+-----------------+
| IsEditable                   | \[in\] Variant  |
|                              | item,\          |
|                              | \[in\]short     |
|                              | action,\        |
|                              | \[retval, out\] |
|                              | Boolean         |
|                              | isEditable      |
+------------------------------+-----------------+
| IsKeypointSelected           | \[in\] Variant  |
|                              | item,\          |
|                              | \[in\]long      |
|                              | keypoint,\      |
|                              | \[retval, out\] |
|                              | Boolean         |
|                              | isSelected      |
+------------------------------+-----------------+
| KeypointType                 | \[in\] Variant  |
|                              | item,\          |
|                              | \[in\]long      |
|                              | keypoint,\      |
|                              | \[retval, out\] |
|                              | Long type       |
+------------------------------+-----------------+
| Move                         | \[in\] Object   |
|                              | point           |
+------------------------------+-----------------+
| RemoveAllGeometries          |                 |
+------------------------------+-----------------+
| RemoveGeometry               | \[in\] Variant  |
|                              | item            |
+------------------------------+-----------------+
| RemoveMapView                | \[in\] Object   |
|                              | MapView         |
+------------------------------+-----------------+
| Rotate                       | \[in\] Object   |
|                              | point           |
+------------------------------+-----------------+
| SelectAllKeypoints           | \[in\] Variant  |
|                              | item,\          |
|                              | \[optional,     |
|                              | in\] Variant    |
|                              | keyptStyle      |
+------------------------------+-----------------+
| SelectKeypoint               | \[in\] Variant  |
|                              | item,\          |
|                              | \[in\]long      |
|                              | keypoint,\      |
|                              | \[optional,     |
|                              | in\] Variant    |
|                              | keyptStyle      |
+------------------------------+-----------------+
| SetKeypointStyle             | \[in\] Variant  |
|                              | item,\          |
|                              | \[in\]long      |
|                              | keypointType    |
+------------------------------+-----------------+
| UnSelectAllKeypoints         | \[in\] Variant  |
|                              | item            |
+------------------------------+-----------------+
| UnSelectKeypoint             | \[in\] Variant  |
|                              | item,\          |
|                              | \[in\]long      |
|                              | keypoint,\      |
|                              | \[in\] Variant  |
|                              | style           |
+------------------------------+-----------------+

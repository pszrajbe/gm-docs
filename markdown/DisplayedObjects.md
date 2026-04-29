# DisplayedObjects

[DisplayedObjects]{style="font-weight: bold;"} object contains selected
or highlighted objects in a Map View.

[Typelib:]{style="font-weight: bold;"} PView     [ProgID:
]{style="font-weight: bold;"}GeoMedia.DisplayedObjects

+---------------------------------------+---------------------+---+
| Properties:                           |                     |   |
+---------------------------------------+---------------------+---+
| Count                                 | Long                | r |
+---------------------------------------+---------------------+---+

 

+-----------------+-------------------------+
| Methods:        |                         |
+-----------------+-------------------------+
| Add             |                         |
+-----------------+-------------------------+
| Clear           |                         |
+-----------------+-------------------------+
| GetRange        | \[in\] Object pGMObj,\  |
|                 | \[out\] Double x1,\     |
|                 | \[out\] Double y1,\     |
|                 | \[out\] Double z1,\     |
|                 | \[out\] Double x2,\     |
|                 | \[out\] Double y2,\     |
|                 | \[out\] Double z2       |
+-----------------+-------------------------+
| IsMember        | \[in\] Object pGMObj,\  |
|                 | \[out\] Boolean pMbr    |
|                 |                         |
+-----------------+-------------------------+
| Item            | \[in\] Variant vIndex   |
+-----------------+-------------------------+
| Remove          | \[in\] Object pGMObject |
+-----------------+-------------------------+
| SetDisplayColor | \[in\] Long displayClr  |
+-----------------+-------------------------+

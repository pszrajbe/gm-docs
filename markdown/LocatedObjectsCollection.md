# LocatedObjectsCollection

[LocatedObjectsCollection]{style="font-weight: bold;"} contains all
features found by the SmartLocateService Locate method.

[Typelib:]{style="font-weight: bold;"} PView    [ProgID:
]{style="font-weight: bold;"}GeoMedia.LocatedObjectsCollection

+------------------------------------------+---------------+-----+
| Properties:                              |               |     |
+------------------------------------------+---------------+-----+
| Count                                    | Long          | r   |
+------------------------------------------+---------------+-----+
| MaxNumOfObjects                          | Long          | r/w |
+------------------------------------------+---------------+-----+

 

+-----------------------+-----------+
| Methods:              |           |
+-----------------------+-----------+
| Add                   | \[in\]    |
|                       | Object    |
|                       | pObject   |
+-----------------------+-----------+
| Clear                 |           |
+-----------------------+-----------+
| Delete                | \[in\]    |
|                       | Object    |
|                       | pObject   |
+-----------------------+-----------+
| IsMember              | \[in\]    |
|                       | Object    |
|                       | pObject,\ |
|                       | \[out\]   |
|                       | Boolean   |
|                       | pMember   |
+-----------------------+-----------+
| Item                  | \[in\]    |
|                       | Variant   |
|                       | index     |
+-----------------------+-----------+

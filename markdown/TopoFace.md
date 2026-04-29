# TopoFace

The[ TopoFace ]{style="font-weight: bold;"}object is the result produced
by the [GetFace]{style="font-weight: bold;"} method of the
[TopoSystem]{style="font-weight: bold;"} object, as well as other
properties and methods in the topology platform. This object returns
information about the face and its relationships with outer topological
primitives.

[Typelib:]{style="font-weight: bold;"} GTPS  
[ProgID:]{style="font-weight: bold;"} n/a

+----------------------------------+---------------------------+---+
| Properties:                      |                           |   |
+----------------------------------+---------------------------+---+
| Exterior                         | TopoRing\*                | r |
+----------------------------------+---------------------------+---+
| FeatureCount                     | Long                      | r |
+----------------------------------+---------------------------+---+
| GeometryBlob                     | Variant                   | r |
+----------------------------------+---------------------------+---+
| Holes                            | TopoRings\*               | r |
+----------------------------------+---------------------------+---+
| ID                               | Long                      | r |
+----------------------------------+---------------------------+---+
| ParentFace                       | TopoFace\*                | r |
+----------------------------------+---------------------------+---+

 

+-----------------------------------+---------+
| Methods:                          |         |
+-----------------------------------+---------+
| GetCentroid                       | \[out\] |
|                                   | Double  |
|                                   | x,\     |
|                                   | \[out\] |
|                                   | Double  |
|                                   | y,\     |
|                                   | \[out\] |
|                                   | Double  |
|                                   | z       |
+-----------------------------------+---------+
| GetFeatureID                      | \[in\]  |
|                                   | Long    |
|                                   | index   |
+-----------------------------------+---------+

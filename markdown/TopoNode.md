# TopoNode

The[ TopoNode ]{style="font-weight: bold;"}object is the result produced
by the [GetNode]{style="font-weight: bold;"} method of the
[TopoSystem]{style="font-weight: bold;"} object, as well as other
properties and methods in the topology platform. This object returns
information about a node and its relationship with other topological
primitives.

[Typelib:]{style="font-weight: bold;"} GTPS [ProgID:]{style="font-weight: bold;"}
n/a

+----------------------------------+---------------------------+---+
| Properties:                      |                           |   |
+----------------------------------+---------------------------+---+
| EdgeCount                        | Long                      | r |
+----------------------------------+---------------------------+---+
| FeatureCount                     | Long                      | r |
+----------------------------------+---------------------------+---+
| GeometryBlob                     | Variant                   | r |
+----------------------------------+---------------------------+---+
| ID                               | Long                      | r |
+----------------------------------+---------------------------+---+
| NextEdge                         | TopoEdge\*                | r |
+----------------------------------+---------------------------+---+
| ParentFace                       | TopoFace\*                | r |
+----------------------------------+---------------------------+---+

 

+-----------------------------------+----------------------------------+
| Methods:                          |                                  |
+-----------------------------------+----------------------------------+
| GetCoordinate                     | \[out\]Double x,\                |
|                                   | \[out\] Double y,\               |
|                                   | \[out\] Double z                 |
+-----------------------------------+----------------------------------+
| GetFeatureID                      | \[in\] Long index                |
+-----------------------------------+----------------------------------+
| ResetNextEdge                     |                                  |
+-----------------------------------+----------------------------------+

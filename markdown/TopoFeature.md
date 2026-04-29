# TopoFeature

The[ TopoFeature ]{style="font-weight: bold;"}object is the result
produced by the [GetFeature]{style="font-weight: bold;"} method of the
[TopoSystem]{style="font-weight: bold;"} object, as well as other
properties and methods in the topology platform. This object returns
information about a feature and its relationships with topological
primatives.

[Typelib:]{style="font-weight: bold;"} GTPS  
[ProgID:]{style="font-weight: bold;"} n/a

+------------------------------------+----------------------+---------+
| Properties:                        |                      |         |
+------------------------------------+----------------------+---------+
| ChainCount                         | Long                 | r       |
+------------------------------------+----------------------+---------+
| EdgeCount                          | Long                 | r       |
+------------------------------------+----------------------+---------+
| FaceCount                          | Long                 | r       |
+------------------------------------+----------------------+---------+
| GeometryBlob                       | Variant              | r       |
+------------------------------------+----------------------+---------+
| ID                                 | Long                 | r       |
+------------------------------------+----------------------+---------+
| NoteCount                          | Long                 | r       |
+------------------------------------+----------------------+---------+

 

+--------------------------------+----------------+
| Methods:                       |                |
+--------------------------------+----------------+
| GetChainID                     | \[in\] Long    |
|                                | index,\        |
|                                | \[out,retval\] |
|                                | Long           |
+--------------------------------+----------------+
| GetEdgeID                      | \[in\] Long    |
|                                | index          |
+--------------------------------+----------------+
| GetFaceID                      | \[in\] Long    |
|                                | index          |
+--------------------------------+----------------+
| GetNodeID                      | \[in\] Long    |
|                                | index          |
+--------------------------------+----------------+

# TopoSystem

The **TopoSystem** object is a collection of topological primitives:
edges, nodes, and faces. It also contains information about spatial
relations between topological primitives and input geometries.,
features, and groups.

**Typelib:** GTPS  **ProgID:** n/a

+-------------------------------------+------------------+------------+
| **Properties:**                     |                  |            |
+-------------------------------------+------------------+------------+
| ChainCount                          | Long             | r          |
+-------------------------------------+------------------+------------+
| EdgeCount                           | Long             | r          |
+-------------------------------------+------------------+------------+
| FaceCount                           | Long             | r          |
+-------------------------------------+------------------+------------+
| FeatureCount                        | Long             | r          |
+-------------------------------------+------------------+------------+
| NodeCount                           | Long             | r          |
+-------------------------------------+------------------+------------+

 

+------------------------------+-------------------------+
| **Methods:**                 |                         |
+------------------------------+-------------------------+
| Clone                        | \[out, retval\]         |
|                              |  TopoSystem\*\*         |
+------------------------------+-------------------------+
| GetChain                     | \[in\] Long index,\     |
|                              | \[out, retval\]         |
|                              | TopoChain               |
+------------------------------+-------------------------+
| GetEdge                      | \[in\] Long index       |
+------------------------------+-------------------------+
| GetFace                      | \[in\] Long index       |
+------------------------------+-------------------------+
| GetFaceByPoint               | \[in\] Double x,\       |
|                              | \[in\] Double y         |
+------------------------------+-------------------------+
| GetFeature                   | \[in\] Long feature_id  |
+------------------------------+-------------------------+
| GetNode                      | \[in\] Long index       |
+------------------------------+-------------------------+
| GetSpatialDifferences        | \[in\] Long             |
|                              | mask_group_id           |
+------------------------------+-------------------------+
| GetSpatialIntersections      | \[in\] Long             |
|                              | first_group_ind,\       |
|                              | \[in\] Long             |
|                              | second_group_ind,\      |
|                              | \[in\] Long filter      |
+------------------------------+-------------------------+
| GetSpatialUnions             | \[in\] Long group_ind\  |
|                              | \[in\] Long             |
|                              | merge_condition         |
+------------------------------+-------------------------+
| Smooth                       | \[in\] Variant          |
|                              | lookahead_point_count\  |
|                              | \[in\] Variant          |
|                              | attenuation_factor\     |
|                              | \[in\] Variant          |
|                              | densification_tolerance |
+------------------------------+-------------------------+
| Simplify                     | \[in\] Variant          |
|                              | xy_tolerance\           |
|                              | \[in\] Variant          |
|                              | z_tolerance             |
+------------------------------+-------------------------+

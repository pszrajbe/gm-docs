# RelationshipMatrix Property

### Description

The **RelationshipMatrix** property returns the actual relationship
between the two related features identified by the
**FirstGroupFeatureID** and **SecondGroupFeatureID** properties.

### Syntax

object.**RelationshipMatrix**

### Elements

**object**

Required. The **SpatialIntersections** object.

### DataType

Read-only long

### Remarks

This is the standard nine-intersection matrix packed in row major order.
It represents the actual relationship between the two features. Although
the related features did at least minimally satisfy the *filter*
specified on the call to **GetSpatialIntersections**, the
**RelationshipMatrix** may vary from that filter as it describes the
actual relationship of these two features.

For example, if the filter "Group 1 touches Group 2" is used, and
feature #10 from Group 1 is entirely contained by feature #20 from Group
2, then the **RelationshipMatrix** for these two features will indicate
"entirely contained by." Note that this matrix may not directly
correspond to the fixed set of [Topology Spatial Operator
Constants](TO_untitled00000033.htm) that are delivered.

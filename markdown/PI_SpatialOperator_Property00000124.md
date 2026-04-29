# SpatialOperator Property

### Description

The **SpatialOperator** property gets or sets the operator to use in
analyzing whether two geometries intersect in the event that geometry
fields are identified in the InputGeometryFieldName and
DetailGeometryFieldName properties. The operator is used in the context:
\<input operand\> \<spatial operator\> \<detail operand\>; that is,
input contains detail.

### Syntax

object.**SpatialOperator**

### Elements

**object**

Required. The **AggregationPipe** object.

### DataType

Read-Write Long

### Remarks

This property is required before the OutputRecordset can be referenced.
The following constants may be used for this property (default is
gmsqContains):

- gmsqMeet - 1
- gmsqOverlap - 2
- gmsqContains - 3
- gmsqContainedBy - 4
- gmsqEntirelyContains - 5
- gmsqEntirelyContainedBy - 6
- gmsqSpatiallyEqual - 7
- gmsqTouches - 8
- gmsqWithinDistance - 9
- gmsqIsNearestTo - 10
- gmsqAccumulatesNearest - 11

The *gmsqIsNearestTo* operator provides aggregation of each detail to
the one nearest input feature. When this operator is used, the
**ResolutionOperator** is ignored.

The *gmsqAccumulatesNearest* operator provides aggregation of the
closest detail feature(s) to each input feature.

When the Nearest operators are used, the detailed features to be
aggregated are sorted in order from nearest to farthest.

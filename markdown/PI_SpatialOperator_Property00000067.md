# SpatialOperator Property

### Description

The **SpatialOperator** property sets the operator to use in analyzing
whether two geometries intersect.

### Syntax

object.**SpatialOperator**

### Elements

**object**

Required. The **SpatialIntersectionPipe** object.

### DataType

Read-Write long

### Remarks

This property is required before the **OutputRecordset** can be
referenced. The following constants may be used for this property
(default is *gmsqTouches*):

gmsqMeet\
gmsqOverlap\
gmsqContains\
gmsqContainedBy\
gmsqEntirelyContains\
gmsqEntirelyContainedBy\
gmsqSpatiallyEqual\
gmsqTouches\

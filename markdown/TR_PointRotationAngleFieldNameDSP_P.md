# PointRotationAngleFieldName Property

### Description

The **PointRotationAngleFieldName** property gets or sets the name of a
field in the EventRecordset that contains the rotation angle, to be used
to generate output geometry in the case of point events.

### Syntax

object.**PointRotationAngleFieldName**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

The **PointRotationAngleFieldName** is optional. The default value is
NULL. The field storing the values should be of type double. Its unit is
rad. If this property is set, the actual display point rotation angle
will be as follows:

If **AlignPointsToLRS** is TRUE: Angle that is perpendicular to LRS +
PointRotationAngle + value of PointRotationAngleFieldName

If **AlignPointsToLRS** is FALSE: PointRotationAngle + value of
PointRotationAngleFieldName

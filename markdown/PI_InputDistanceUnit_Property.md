# InputDistanceUnit Property

### Description

The **InputDistanceUnit** property sets or gets the linear unit of
measure for the data in the **InputDistance** property or the field
named by the **InputDistanceFieldName** property.

### Syntax

object.**InputDistanceUnit**

### Elements

**object**

Required. The **BufferPipe** object.

### DataType

Read-Write Long

### Remarks

This property is required before the OutputRecordset can be referenced.

The value in this property must be the unit ID for any distance unit of
measure (unit type = igUnitDistance) defined by the UnitsOfMeasure
object. Default value is igDistanceMeter.

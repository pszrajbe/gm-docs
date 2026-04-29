# OutputGeometryFieldName Property

### Description

The **OutputGeometryFieldName** property specifies the name of the
output recordset field that contains the center points. The field type
for the **OutputGeometryFieldName** is *gdbSpatial* (type) / *gdbPoint*
(subtype).

### Syntax

object.**OutputGeometryFieldName**

### Elements

**object**

Required. The **CenterPointPipe** object.

### DataType

Read/Write String

### Remarks

Currently, only individual oriented point geometries \[default
orientation vector (1,0,0)\] are output to this field.

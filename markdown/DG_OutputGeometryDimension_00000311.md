# OutputGeometryDimension Property

### Description

The **OutputGeometryDimension** property value specifies the dimension
of the graphic object coordinates being exported. By default, the
service object exports 3D coordinates. If the value specified is 2, the
service object exports 2D coordinates for each graphic object.
Acceptable values are 2 or 3 only.

### Syntax

object.**OutputGeometryDimension**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### DataType

Read-Write Long

### Remarks

The default value is 3.

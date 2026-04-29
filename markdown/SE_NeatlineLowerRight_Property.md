# NeatlineLowerRight Property

### Description

The **NeatlineLowerRight** property specifies the point that defines the
lower-right extent of the cartographic grid neatline.

### Syntax

object.**NeatlineLowerRight**

### Elements

**object**

Required. The **LayoutWindowPlacementService** object.

### DataType

Read/Write, Pbasic.Point

### Remarks

The value for this optional property is specified and returned in meters
for a projected neatline and in radians for a geographic neatline. The
default value is set during the **LoadCartographicGridDefinition**
method, which loads an XML file.

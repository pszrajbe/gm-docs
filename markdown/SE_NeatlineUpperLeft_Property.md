# NeatlineUpperLeft Property

### Description

The **NeatlineUpperLeft** property specifies the point that defines the
upper-left extent of the cartographic grid neatline.

### Syntax

object.**NeatlineUpperLeft**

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

# ZValueMode Property

### Description

The **ZValueMode** property specifies the treatment of the Z value
during edit operations.

### Syntax

object.**ZValueMode**

### Elements

**object**

Required. The **GeometryEditService** object.

### DataType

Read/Write Enum

### Remarks

The **ZValueMode** may have one of the following constant values:

- *gmgesIgnoreZ* (1) Z-values of edited vertices are unchanged.
- *gmgesCalculateDeltaZ* (2) Z-values of edited vertices are generated
  by calculating the delta distance from the BeginMove point and the
  EndMove point.

The default value is *gmgesIgnoreZ*.

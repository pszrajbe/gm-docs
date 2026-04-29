# OutputCoordSystemDescription Property

### Description

The **OutputCoordSystemDescription** property specifies the MapInfo
coordinate system that is applicable to the data being exported to the
MIF file. This text string is written verbatim to the MIF file header.

### Syntax

object.**OutputCoordSystemDescription**

### Elements

**object**

Required. The **ExportToMapInfoService** object.

### DataType

Read-Write String

### Remarks

The coordinate system needs to be specified when the coordinates are not
in geographic coordinates. This property is optional.

# MaintainSlope Property

### Description

The **MaintainSlope** property specifies if the snap point should
maintain the slope defined by the *AnchorPoint* and the *InputPoint*.
This option is only honored by the operation if the *AnchorPoint* is
set.

### Syntax

object.**MaintainSlope**

### Elements

**object**

Required. The **SnapOptions** object.

### DataType

Read-Write Boolean

### Remarks

The default value is False. If this is set to True, raster cannot be
snapped to.

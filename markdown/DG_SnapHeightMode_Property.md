# SnapHeightMode Property

### Description

When the **SnapHeightMode** property is set to *gmssFixedHeight,* the
**AdvancedSnapService** object returns a snap point whose Z values is
set to the default height set by the callee (command or service); or, if
set to *gmssSnappedHeight*, then the Z value of the snap point will be
set to the Z value of the feature to which has been snapped. The default
value for this property is *gmssSnappedHeight*.

### Syntax

object.**SnapHeightMode**

### Elements

**object**

Required. The **AdvancedSnapService** object.

### DataType

Read-Write SnapHeightConstants

### Remarks

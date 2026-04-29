# SnapHeightMode Property

### Description

If the **SnapHeightMode** property is set to *gmssFixedHeight*, the Snap
Operation produces a snap point whose Z values is set to the default
height set by the **FixedHeight** property; or, if set to
*gmssSnappedHeight*, the Z value of the snap point will be set to the Z
value of the geometry to which it has been snapped. The default value
for this property is *gmssSnappedHeight*.

### Syntax

object.**SnapHeightMode**

### Elements

**object**

Required. The **SnapOptions** object.

### DataType

Read-Write *SnapHeightConstants*

### Remarks

The default value is *gmssSnappedHeight*. When *gmssSnappedHeight* is
set, the Z value of the snap point will be interpolated if it is not
snapped to a vertex on the snapped geometry. Otherwise, it will be the Z
value at the snapped location.

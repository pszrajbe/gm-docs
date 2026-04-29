# AngleMode Property

### Description

The **AngleMode** property indicates the angle mode for calculating the
resulting angle (or orientation) while performing the spin operation.

### Syntax

object.**AngleMode**

### Elements

**object**

Required. The **CustomEditGeometryAdvisor** object.

### DataType

Read-Only *AngleModeConstants*

### Remarks

The valid values are *gmegoAngleModeRelative* (0, the default) and
*gmegoAngleModeAbsolute* (1).

If the **AngleMode** value is *gmegoAngleModeRelative*, the resulting
orientation after the spin is relative to the geometry's orientation
before the spin.

If the **AngleMode** value is *gmegoAngleModeAbsolute*, the resulting
orientation after the spin is with respect to the positive X-axis.

See [EditGeometryTypeConstants](DG_EditGeometryTypeConstants.htm) for
details.

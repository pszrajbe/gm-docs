# Break Property

### Description

If the snapped feature is linear, the **Break** property indicates
whether or not the linear snapped feature is broken into two new
features at the snap point.

### Syntax

object.**Break**

### Elements

**object**

Required. The **UpdateSnappedFeatureOptions** object.

### DataType

Read-Write Boolean

### Remarks

Optional; the default value is False. If the value is set to True, and
the snapped feature is linear, a break is attempted first, regardless of
the other property values.

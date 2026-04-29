# AddCoincidentVertex Property

### Description

If the snapped feature is not a point, the **AddCoincidentVertex**
property indicates whether or not a coincident vertex is added to the
snapped feature at the snap point.

### Syntax

object.**AddCoincidentVertex**

### Elements

**object**

Required. The **UpdateSnappedFeatureOptions** object.

### DataType

Read-Write Boolean

### Remarks

Optional; the default value is False. This property is honored only if
the **Break** property is False, if the snapped feature is an area, or
if an attempted break fails.

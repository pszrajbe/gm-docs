# ExcludeFromSnap Property

### Description

The **ExcludeFromSnap** property points to a collection of located
objects to exclude from a snap operation.

### Syntax

object.**ExcludeFromSnap**

### Elements

**object**

Required. The **GeometryPlacementService** object.

### DataType

Write-only Collection

### Remarks

The **ExcludeFromSnap** property specifies the features to which the
**GeometryPlacementService** can snap. For example, when redigitizing a
feature, a command should not snap back to the same feature. Therefore,
once that feature is selected, the **ExcludeFromSnap** prevents
digitizing from snapping to it**.**

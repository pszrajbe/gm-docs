# TemporaryCoincidentDirection Property

### Description

For area features, the **TemporaryCoincidentDirection** property
specifies whether to traverse the coincident geometry feature in the
order it was digitized or the alternate route.

### Syntax

object.**TemporaryCoincidentDirection**

### Elements

**object**

Required. The **GeometryPlacementService** object.

### DataType

Read-Write long

### Remarks

The **Text** defaults gmgpsForwardDirection, but can be set to
gmgpsBackwardDirection. The value remains active for the
GeometryPlacementService object, until changed.

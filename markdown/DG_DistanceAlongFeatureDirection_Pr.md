# DistanceAlongFeatureDirection Property

### Description

In *distance along feature temporary placement* mode, the
**DistanceAlongFeatureDirection** property specifies the direction of
digitizing along the existing feature to use in determining on which
side of the cursor to snap the next vertex.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**DistanceAlongFeatureDirection**

### Elements

**object**

Required. The **GeometryPlacementService** object.

### DataType

Read-Write Long

### Remarks

DistanceAlongFeatureDirection defaults to *gmgpsForwardDirection*.

If the specified **Distance** is greater than the length of the feature
from the snap point in the specified direction, the opposite direction
is used. If the specified **Distance** is also greater than the length
of the feature from the snap point in the opposite direction, no point
is generated.

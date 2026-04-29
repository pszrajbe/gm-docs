# OutputSpaceID Property

### Description

The **OutputSpaceID** property defines the reference space identifier of
points on output when they are being transformed from the reference
space of System 1 to the reference space of System 2.

### Syntax

object.**OutputSpaceID**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-Write Long

### Remarks

The **InputPointType**, **InputSpaceID**, **OutputPointType**, and
**OutputSpaceID** properties must all be defined in order to use the
**IsTransformationValid**, **TransformPoint**, and **TransformPoints**
methods.

When setting the **OutputSpaceID** property, the value must be greater
than zero.

The values used to define the **InputSpaceID** and **OutputSpaceID**
properties will typically be the values which are intended to be used
for the *InputSpaceID* and *OutputSpaceID* arguments of the
**IsTransformationValid**, **TransformPoint**, and **TransformPoints**
methods. When a **LeastSquares** object is being used to transform
between similar point types across different reference spaces (as might
typically occur with raster or digitizer board registration, where one
transforms from "storage coordinates" of the raster or digitizer board
to "storage coordinates" of the application workspace), then the two
space IDs are different. When a **LeastSquares** object is being used to
transform between different point types (as might occur if registration
was being used to simulate projection mapping equations), then the two
space IDs are identical.

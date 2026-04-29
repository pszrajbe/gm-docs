# InputPointType Property

### Description

The **InputPointType** property defines the point type of points on
input when they are being transformed from the reference space of System
1 to the reference space of System 2.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**InputPointType**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-Write Constant

### Remarks

The **InputPointType**, **InputSpaceID**, **OutputPointType**, and
**OutputSpaceID** properties must all be defined in order to use the
**IsTransformationValid**, **TransformPoint**, and **TransformPoints**
methods.

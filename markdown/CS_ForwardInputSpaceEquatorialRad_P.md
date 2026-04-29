# ForwardInputSpaceEquatorialRad Property

### Description

The **ForwardInputSpaceEquatorialRad** property defines the equatorial
radius for the forward input space reference ellipsoid for the
**StandardMolodensky** object. This property is always in meters.

This property can only be set if the **ForwardInputSpaceEllipsoidVal**
and **ForwardInputSpaceEllipsoidStr** are set to the user-defined
reference ellipsoid.

When setting the **ForwardInputSpaceEquatorialRad** property the value
must be greater than 0.0.

### Syntax

object.**ForwardInputSpaceEquatorialRad**

### Elements

**object**

Required. The **StandardMolodensky** object.

### DataType

Read-write Double

### Remarks

Setting the forward input space reference ellipsoid to any value other
than user-defined or undefined automatically sets the equatorial radius
ellipsoid parameter.

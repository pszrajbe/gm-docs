# ForwardInputSpaceEccentricity Property

### Description

The **ForwardInputSpaceEccentricity** property defines the eccentricity
for the forward input space reference ellipsoid for the
**StandardMolodensky** object. This property is unitless.

This property can only be set if the **ForwardInputSpaceEllipsoidVal**
and **ForwardInputSpaceEllipsoidStr** are set to the user-defined
reference ellipsoid.

The **ForwardInputSpaceEccentricity** property accepts a value equal to
or greater than 0.0 and less than 1.0.

------------------------------------------------------------------------

**Note:** Setting this property to less than 0.0 or to 1.0 or greater
will produce an error.

------------------------------------------------------------------------

### Syntax

object.**ForwardInputSpaceEccentricity**

### Elements

**object**

Required. The **StandardMolodensky** object.

### DataType

Read-write Double

### Remarks

Setting the forward input space reference ellipsoid to any value other
than user-defined or undefined automatically sets the eccentricity
ellipsoid parameter.

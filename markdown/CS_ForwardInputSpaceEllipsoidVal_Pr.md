# ForwardInputSpaceEllipsoidVal Property

### Description

The **ForwardInputSpaceEllipsoidVal** property sets the forward input
space reference ellipsoid used by the **StandardMolodensky** object by
assigning a predefined reference ellipsoid constant to the property.
This property also returns the constant value for the currently assigned
forward input space reference ellipsoid.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**ForwardInputSpaceEllipsoidVal**

### Elements

**object**

Required. The **StandardMolodensky** object.

### DataType

Read-write Double

### Remarks

The Standard Molodensky forward input space reference ellipsoid will be
set automatically when the datum transformation\'s forward input space
geodetic datum is set, provided that datum is not explicitly undefined
or user-defined. Because a named horizontal datum has this ability to
automatically set Standard Molodensky ellipsoid information, a named
datum is preferable to the user-defined datum setting.

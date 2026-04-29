# SetOrigin Method (SmartFrame2d, Symbol2d, . . .)

::: {align="left"}
  --
  --
:::

Description

For the specified objects, the SetOrigin method defines the origin X, Y
coordinates.

For the SheetWindow object, this method redefines the offset between the
lower left corner of the window and the its origin.

For SmartFrame2d and SmartFrame2dStyle objects, this method defines the
X, Y offsets of the origin of the frame from the origin of the container
object.

For the Symbol2d object, this method defines the origin of the symbol
relative to the origin of the Sheet object

Syntax

[object]{.variable}.[SetOrigin*(x, y)*]{.label}

  ----------- ----------- -------------------------------------------------------------------------------
  Parameter   Data Type   Description
  x           double      Required. This parameter defines the X-coordinate to which the origin is set.
  y           double      Required. This parameter defines the Y-coordinate to which the origin is set.
  ----------- ----------- -------------------------------------------------------------------------------

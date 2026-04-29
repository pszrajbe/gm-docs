# GetOrigin Method (SmartFrame2d, Symbol2d, . . .)

::: {align="left"}
  --
  --
:::

Description

For the applicable objects, this method returns the specified X, Y
coordinates.

For the SheetWindow object, this method returns the offset of the object
from the lower left corner of the window to the lower left corner of the
object.

For the SmartFrame2d and SmartFrame2dStyle objects, this method returns
the X, Y offsets of the origin of the frame from the origin of the
container.

For the Symbol2d object, this method returns the origin of the symbol
relative to the origin of the Sheet object.

Syntax

[object]{.variable}.[GetOrigin*(x, y)*]{.label}

  ----------- ----------- ---------------------------------------------------------------------------------
  Parameter   Data Type   Description
  x           double      Required. This parameter defines the X-coordinate of the origin to be returned.
  y           double      Required. This parameter defines the Y-coordinate of the origin to be returned.
  ----------- ----------- ---------------------------------------------------------------------------------

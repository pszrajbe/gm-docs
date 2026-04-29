# AddBy2Points Method (SmartFrames2d)

::: {align="left"}
  --
  --
:::

Description

The AddBy2Points method creates a SmartFrame2d object by specifying the
upper left and lower right corners of the frame.  Defaults for
miscellaneous state data will be retrieved from the style.

Syntax

[object]{.variable}.[AddBy2Points*(StyleName, X1, Y1, X2, Y2)*]{.label}

  ----------- ----------- -------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  StyleName   String      Required. This parameter defines the name of the style that is used to get the default state data for the SmartFrame2d object.
  X1          double      Required. This parameter defines the X-coordinate of the upper left corner of the frame that is specified in the world coordinate system of the container.
  Y1          double      Required. This parameter defines the Y-coordinate of the upper left corner of the frame that is specified in the world coordinate system of the container.
  X2          double      Required. This parameter defines the X-coordinate of the lower right corner of the frame that is specified in the world coordinate system of the container.
  Y2          double      Required. This parameter defines the Y-coordinate of the lower right corner of the frame that is specified in the world coordinate system of the container.
  ----------- ----------- -------------------------------------------------------------------------------------------------------------------------------------------------------------

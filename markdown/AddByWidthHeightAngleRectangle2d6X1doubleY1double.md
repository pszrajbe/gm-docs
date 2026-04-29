# AddByWidthHeightAngle Method

::: {align="left"}
  --
  --
:::

Description

The AddByWidthHeightAngle method creates a Rectangle2d that is defined
by the corner placement point, width, height and a specified rotation
angle.  This Rectangle2d object is added to the Rectangles2d collection.

Syntax

[object]{.variable}.[AddByWidthHeightAngle*(X1, Y1, Width, Height,
Angle([\[Orientation\]]{.variable})*]{.label}

  ------------- ----------- ------------------------------------------------------------------------------------
  Parameter     Data Type   Description
  X1            double      Required. This parameter defines the X-value of the center point of the rectangle.
  Y1            double      Required. This parameter defines the Y-value of the center point of the rectangle.
  Width         double      Required. This parameter defines the width of the rectangle.
  Height        double      Required. This parameter defines the height of the rectangle.
  Angle         double      Required. This parameter defines the rotation angle of the rectangle.
  Orientation   VARIANT     Optional. This parameter defines the orientation of the Rectangle2d object.
  ------------- ----------- ------------------------------------------------------------------------------------

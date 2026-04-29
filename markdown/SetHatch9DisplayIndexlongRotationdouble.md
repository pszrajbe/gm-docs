# SetHatch Method

::: {align="left"}
  --
  --
:::

Description

The SetHatch method modifies one or more characteristics of an existing
linear element that is used in a hatch pattern.  Each element has a
display index that is assigned sequentially according to the order in
which it is created.  To modify a linear element, specify the display
index for that element and the characteristics such as rotation
angle.  Characteristics that are not specified in this method retain
their original values.

Syntax

[object]{.variable}.[SetHatch*(DisplayIndex, Rotation, XOrigin, YOrigin,
Spacing, Shift, Color, Width, DashTypeName)*]{.label}

  -------------- ---------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter      Data Type        Description
  DisplayIndex   long             Required. This parameter defines the value that contains the display index for the linear element. This value is the sequence number in which the linear element is created.
  Rotation       double           Required. This parameter defines the value of the angle at which the linear element is placed. The angle is specified as horizontal to the right of zero and rotates counter clockwise to be measured for positive angles. Negative angles values may be specified but these angles are translated as a positive value. The angular units are the active angular readout unit.
  XOrigin        double           Required. This parameter defines the X-coordinate for the beginning of the linear element. The first or primary linear element placed must have an X-origin that is equal to 0. This value cannot be modified for the primary (first place) linear element.
  YOrigin        double           Required. This parameter defines the Y-coordinate for the beginning of the linear element. The first or primary linear element placed must have an Y-origin that is equal to 0. This value cannot be modified for the primary (first place) linear element.
  Spacing        double           Required. This parameter defines the horizontal distance at which to repeat the linear element in the hatch pattern.
  Shift          double           Required. This parameter defines the vertical distance at which to repeat the linear element in the hatch pattern.
  Color          ColorConstants   Required. This parameter defines the color of the linear element if it is not the default color.
  Width          double           Required. This parameter defines the width of the linear element if it is not the default width.
  DashTypeName   String           Required. This parameter defines the valid String that can be used to specify the dash type.
  -------------- ---------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Remarks

The following are valid line style (dashtype) strings for this method:

Continuous

Dash

Chain

Centered Chain

Double Chain

Dot

Dash Dot

Dash Dash Dot

Dash Dot Dot

End Gap

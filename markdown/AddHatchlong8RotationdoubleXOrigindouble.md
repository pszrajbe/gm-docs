# AddHatch Method

::: {align="left"}
  --
  --
:::

Description

The AddHatch method creates a linear (vector) element to be used in the
hatch pattern.  The first linear element that is added to the pattern is
assigned the display index of 1 and must have an origin of 0, 0
coordinates.  Each linear element that is added to the pattern is
assigned the next sequential display index number.

Syntax

[object]{.variable}.[AddHatch*(Rotation, XOrigin, YOrigin, Spacing,
Shift, Color, Width, DashTypeName)*]{.label}

  -------------- ---------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter      Data Type        Description
  Rotation       double           Required. This parameter defines the value of the angle at which the linear element is placed. The angle is specified as horizontal to the right of zero and rotates counter clockwise to be measured for positive angles. Negative angles values may be specified but these angles are translated as a positive value. The angular units are the active angular readout unit.
  XOrigin        double           Required. This parameter defines the X-coordinate for the beginning of the linear element. The first or primary linear element placed must have an X-origin that is equal to 0.
  YOrigin        double           Required. This parameter defines the Y-coordinate for the beginning of the linear element. The first or primary linear element placed must have an Y-origin that is equal to 0.
  Spacing        double           Required. This parameter defines the horizontal distance at which to repeat the linear element in the hatch pattern.
  Shift          double           Required. This parameter defines the vertical distance at which to repeat the linear element in the hatch pattern.
  Color          ColorConstants   Required. This parameter defines the color of the linear element if it is not the default color.
  Width          double           Required. This parameter defines the width of the linear element if it is not the default width.
  DashTypeName   String           Required. This parameter defines the line style name if it is not the active linear style. The following are valid line style (dashtype) strings for this parameter: Continuous, Dash, Chain, Centered Chain, Double Chain, Dot, Dash Dot, Dash Dash Dot, Dash Dot Dot, and End Gap.
  -------------- ---------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Remarks

A line length is not specified because each linear element traverses the
extent of the fill region.  Therefore, to create a non-continuous
section of the hatch pattern, a dash gap patterned line must be
used.  For some hatch patterns, the gaps need to be set so that they
begin the termination at the desired intersections with other lines.

# SweepAngle Property

::: {align="left"}
  --
  --
:::

Description

The SweepAngle property sets or returns the angle in Radians at which
the arc ends with regard to the major axis.  The SweepAngle property is
a read-write Double.  Generally, the sweep angle is the difference
between the ending and starting angle parameters.

Syntax

[object]{.variable}.[SweepAngle]{.label}

Remarks

The StartAngle property and SweepAngle property combine to define the
range of an arc.

For an EllipticalArc2d object, the sweep angle measurement is
illustrated below.  In the left figure the sweep angle is measured
according to the extents of the angle on the circumscribing circle and
indicates 138 degrees.  The appearance of the sweep angle for an ellipse
contrasts to that of a circle because the major and minor axis
measurements are different.

For an ellipse with center at origin and major axis coinciding with
X-axis, the mathematical definition is: t = Angle; x(t) = a cos(t); y(t)
b sin(t).

![](elliparc.jpg)

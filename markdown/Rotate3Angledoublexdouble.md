# Rotate Method

::: {align="left"}
  --
  --
:::

Description

The Rotate method rotates the object about the point of origin that is
specified by the X and Y coordinates, according to the angle which is
specified in Radians.

Syntax

[object]{.variable}.[Rotate*(Angle, x, y)*]{.label}

  ----------- ----------- -----------------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Angle       double      Required. This value specifies the angle in Radians of the rotation.
  x           double      Required. This value specifies the X-value of the origin that the rotation of the object will take place.
  y           double      Required. This value specifies the Y-value of the origin that the rotation of the object will take place.
  ----------- ----------- -----------------------------------------------------------------------------------------------------------

Remarks

If the object is to be rotated about its center point, the origin must
be set to its center point.

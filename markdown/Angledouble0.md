# Angle Property

::: {align="left"}
  --
  --
:::

Description

For the specified objects, this property defines the angle as a Double
value that is measured in radians.  To convert between radians and
degrees, see Remarks section below.

For the Line2d, LineGeometry2d, and Rectangle2d objects, this property
sets or returns the angle of the object from the horizontal position.

For the Vector object, this property returns the angle of the vector.

For the ChamferGeometry2d object, this property sets or returns the
angle between the chamfer and the A-side line.

For the Symbol2d object, this property sets or returns the rotation
angle from the source to the symbol.

For the RectangleGeometry2d object, this property sets or returns the
rotation of the rectangle.

Syntax

[object]{.variable}.[Angle]{.label}

Remarks

To convert between radians and degrees multiply by the following
formulas:

    Convert degrees to radians = degrees \* pi/180

    Convert radians to degrees = radians \* 180/pi.

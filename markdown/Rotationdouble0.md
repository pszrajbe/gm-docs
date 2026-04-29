# Rotation Property

::: {align="left"}
  --
  --
:::

Description

For OLE objects, the Rotation property specifies the angle at which the
object is rotated along its major axis.

For hatch lines, the Rotation property sets or returns the rotation
angle that is used to display hatch lines.

The meaning of this property depends on the fill type.  Get Property
Value returns the master rotation angle for the hatch fill style.  Set
Property Value overrides the master rotation angle of the hatch fill
style.  All hatch lines are rotated as a unit.

Syntax

[object]{.variable}.[Rotation]{.label}

Remarks

For FillStyle objects, before defining the Rotation property, the
PatternName property must be defined.

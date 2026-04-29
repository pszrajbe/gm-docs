# Area Property

::: {align="left"}
  --
  --
:::

Description

The Area property returns the area of the closed object.  The Area
property is defined as a Double property and is read-only for static
geometry objects and read-write for the temporary GeometryServices
objects.

Syntax

[object]{.variable}.[Area]{.label}

Remarks

For Boundary2d objects, the area is calculated as the area of the
outside shape minus the areas of any holes that may be present.

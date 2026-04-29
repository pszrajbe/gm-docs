# BoundingObjects Property

::: {align="left"}
  --
  --
:::

Description

The BoundingObjects property provides access to the BoundingObjects2d
collection object for the given Boundary2d object.  The
BoundingObjects2d collection allows access to the geometric objects on
which the Boundary2d object depends.  The BoundingObjects property is a
read-only property.

Syntax

[object]{.variable}.[BoundingObjects]{.label}

Remarks

This property returns a BoundingObjects2d collection object for the
Boundary2d object.  This collection can be used to iterate through the
objects that define the geometry of the boundary.

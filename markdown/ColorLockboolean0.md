# ColorLock Property

::: {align="left"}
  --
  --
:::

Description

The ColorLock property sets or returns a Boolean value to define the
override style definition of the color of the LinearStyle object.  If
this property is set to True, the color of the LinearStyle object
overrides the color of the geometry in the associated PointStyle
object.  When this property is set to False, the default, the color of
the geometry controls the PointStyle color.

Syntax

[object]{.variable}.[ColorLock]{.label}

Remarks

When this property is True, the StartTerminator and EndTerminator
properties, defining the point styles for the line, also use this
override style.

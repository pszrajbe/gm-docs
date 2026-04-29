# WidthLock Property (LinearStyle)

::: {align="left"}
  --
  --
:::

Description

This property sets or returns the width lock for the LinearStyle object
by returning a Boolean value.  If this is set to True, the width
definition of the LinearStyle object overrides the width of geometry for
the PointStyle objects.  If this is set to False, the PointStyle objects
width definition controls the geometry width.

Syntax

[object]{.variable}.[WidthLock]{.label}

Remarks

When this property is True, the StartTerminator and EndTerminator
properties, defining the point styles for the line, also use this
override style.

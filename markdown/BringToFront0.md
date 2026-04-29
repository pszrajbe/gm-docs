# BringToFront Method

::: {align="left"}
  --
  --
:::

Description

Objects are displayed in a certain front-to-back order which is often
referred to as Z-order.  When overlapping filled objects are displayed
the display of one object can obscure the display of another.  The
BringToFront method changes the display order of objects by moving the
object in front of all other overlapping objects.

Syntax

[object]{.variable}.[BringToFront]{.label}

Remarks

This command is useful when objects are hidden by other objects that are
filled and have a higher priority display.  The BringForward method can
also be used to change the display order of an object.

# SendBackward Method

::: {align="left"}
  --
  --
:::

Description

The SendBackward method changes the display order of objects by moving
an active object to the back of an intersecting object which is the
first object that is located directly behind it.

Syntax

[object]{.variable}.[SendBackward]{.label}

Remarks

Objects are displayed in a front-to-back order which is often referred
to as Z-order.  When objects that are filled are displayed by
overlapping one another, the position priority of one object can obscure
the display of another.  The SendBackward method is useful for changing
the display of hidden objects, when a certain object is hiding other
objects that have a lower display priority.  In this case, you do not
necessarily want to send the object all the way to the back of the
priority list.

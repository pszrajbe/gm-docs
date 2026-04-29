# SendToBack Method

::: {align="left"}
  --
  --
:::

Description

The SendToBack method changes the display order of objects by moving an
active object behind all of the other displayed objects.

Syntax

[object]{.variable}.[SendToBack]{.label}

Remarks

Objects are displayed in a front-to-back order which is often referred
to as Z-order.  When filled objects are displayed by overlapping one
another, the position priority of one object can obscure the display of
another.  The SendToBack method is useful for changing the display of
hidden objects, when a certain object is hiding other objects that have
a lower display priority.  In this case, you do not necessarily want to
send the object all the way to the back of the priority list.  The
SendBackward method can also be used to perform this change in display
order.

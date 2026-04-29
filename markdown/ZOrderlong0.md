# ZOrder Property

::: {align="left"}
  --
  --
:::

Description

The ZOrder property refers to the way in which objects are displayed in
a specific front-to-back order.  This relationship is maintained by
storing a cardinal order position in each object.  An object with a
higher cardinal order number is displayed in front of one with a lower
cardinal order number.  The ZOrder property is a read-only Long.

Syntax

[object]{.variable}.[ZOrder]{.label}

Remarks

A change in the ZOrder property of an object may change how it is
displayed depending upon whether there are filled objects displayed over
it.  For example, changes can be made to the ZOrder property by using
the BringForward method or the SendBackward method.  The value assigned
to the changed object may be altered internally to maintain unique
values on all objects.  Therefore, the value returned for this property
may not be the same value that was originally set.

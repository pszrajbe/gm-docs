# Clear Method

::: {align="left"}
  --
  --
:::

Description

For the DynamicsDisplay object, this method removes the dynamic geometry
that is displayed.  For the HighlightList object, this method removes
the highlight that is displayed.

Syntax

[object]{.variable}.[Clear]{.label}

Remarks

When using the AddGeometry, AddImage, or AddText methods. call the Clear
method to purge the dynamic objects previously displayed.  By flushing
the buffer, call the EndAdd method to display new dynamic objects to the
screen.

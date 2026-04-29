# FillName Property

::: {align="left"}
  --
  --
:::

Description

The FillName property sets or returns the name of the fill style that is
associated with the Boundary2d object.  The FillName property is a
read-write String.

Syntax

[object]{.variable}.[FillName]{.label}

Remarks

This property returns the name of the fill style that is currently
associated with the boundary. This property can be set to associate a
different fill style with the Boundary2d object.  The name assigned to
this property should be the name of an existing fill style.  An
alternate method of assigning a new fill style is to set the active fill
style and then call the UseActiveFillStyle method.

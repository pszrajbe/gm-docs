# Italic Property

::: {align="left"}
  --
  --
:::

Description

The Italic property sets or returns the value to display text as
italic.  If this property is set to True, the current font style is
displayed as italic.  The Italic property is a read-write Boolean.

Syntax

[object]{.variable}.[Italic]{.label}

Remarks

For the TextEdit object, there is always an active insert index or
selection.  Setting a property on the TextEdit object applies to the
current selection or to the text at the current insert index.

This property is used to specify the particular character definition
when using the SetSelect method to define a paragraph style.

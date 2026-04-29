# LineSpacing Property

::: {align="left"}
  --
  --
:::

Description

The LineSpacing property sets or returns the amount of space between two
lines that are in a paragraph of text.  The LineSpacing property is a
read-write Double.

Syntax

[object]{.variable}.[LineSpacing]{.label}

Remarks

For the TextEdit object, there is always an active insert index or
selection.  Setting a property on the TextEdit object applies to the
current selection or to the text at the current insert index.

This property is used to specify the particular character definition
when using the SetSelect method to define a paragraph style.

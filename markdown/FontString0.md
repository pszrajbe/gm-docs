# Font Property

::: {align="left"}
  --
  --
:::

Description

The Font property sets or returns the name of the font.  The Font
property supports the various engineering symbols used by the
DimensionStyle, DimStyle, and the TextEdit objects.  The Font property
is a read-write String.

Syntax

[object]{.variable}.[Font]{.label}

Remarks

For the TextEdit object, there is always an active insert index or
selection.  Setting a property on the TextEdit object applies to the
current selection or to the text at the current insert index.

This property is used to specify the particular character definition
when using the SetSelect method to define a paragraph style.

` textedit.font = "MS PGothic"`\
`textedit.language = 1041 `

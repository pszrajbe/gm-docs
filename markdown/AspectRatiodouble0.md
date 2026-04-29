# AspectRatio Property

::: {align="left"}
  --
  --
:::

Description

The AspectRatio property sets or returns the aspect ratio of the
selected text for the TextEdit object.  This property specifies a Double
value that defines the ratio of the width of the text to its height.

Syntax

[object]{.variable}.[AspectRatio]{.label}

Remarks

For the TextEdit object, there is always an active insert index or
selection.  Setting a property on the TextEdit object applies to the
current selection or to the text at the current insert index.

If a paragraph style is specified when using the SetSelect method of the
TextEdit object, the definition applies to only specific paragraphs that
contain part of the range.  If the range is defined Start = 0, End = 0,
the first paragraph is changed.

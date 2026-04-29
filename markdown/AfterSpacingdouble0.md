# AfterSpacing Property

::: {align="left"}
  --
  --
:::

Description

The AfterSpacing property sets or returns the amount of space below the
last line of a paragraph.  The AfterSpacing property is a read-write
Double.

Syntax

[object]{.variable}.[AfterSpacing]{.label}

Remarks

For the TextEdit object, there is always an active insert index or
selection.  Setting a property on the TextEdit object applies to the
current selection or to the text at the current insert index.

If a paragraph style is specified when using the SetSelect method of the
TextEdit object, the definition applies to only specific paragraphs that
contain part of the range.  If the range is defined Start = 0, End = 0,
the first paragraph is changed.

# ParagraphAlignment Property

::: {align="left"}
  --
  --
:::

Description

This property sets or returns the paragraph alignment of the selected
text for the TextEdit object.  Values with which to define this property
are available in the TextAlignmentConstants.

 

Syntax

[object]{.variable}.[ParagraphAlignment]{.label}

Remarks

For the TextEdit object, there is always an active insert index or
selection.  Setting a property on the TextEdit object applies to the
current selection or to the text at the current insert index.

If a paragraph style is specified when using the SetSelect method of the
TextEdit object, the definition applies to only specific paragraphs that
contain part of the range.  If the range is defined Start = 0, End = 0,
the first paragraph is changed.

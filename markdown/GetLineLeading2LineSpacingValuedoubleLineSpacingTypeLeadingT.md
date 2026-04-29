# GetLineLeading Method

::: {align="left"}
  --
  --
:::

Description

The GetLineLeading method returns the line leading and the leading type
of the specified text style.  The line leading is the spacing definition
that lies between two lines of text of the specific text style.

Syntax

[object]{.variable}.[GetLineLeading*(LineSpacingValue,
LineSpacingType)*]{.label}

  ------------------ ---------------------- -------------------------------------------------------------------------------------------------------------------------------------
  Parameter          Data Type              Description
  LineSpacingValue   double                 Required. This parameter defines the value for the spacing that lies between two lines of text for the specific text style.
  LineSpacingType    LeadingTypeConstants   Required. This parameter defines the value for the type of spacing that lies between two lines of text for the specific text style.
  ------------------ ---------------------- -------------------------------------------------------------------------------------------------------------------------------------

Remarks

For the TextEdit object, there is always an active insert index or
selection.  Setting a property on the TextEdit object applies to the
current selection or to the text at the current insert index.

If a paragraph style is specified when using the SetSelect method of the
TextEdit object, the definition applies to only specific paragraphs that
contain part of the range.  If the range is defined Start = 0, End = 0,
the first paragraph is changed.

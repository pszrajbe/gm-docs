# TextSize Property

::: {align="left"}
  --
  --
:::

Description

The TextSize property sets or returns the size of the text in the
TextBox object.  The TextSize property is a read-write Double.

This property applies to the scalar value only.

Syntax

[object]{.variable}.[TextSize]{.label}

Remarks

To set or return both the scalar value and the specified metric, use the
GetTextSizeAndMethod and SetTextSizeAndMethod (or the GetTextSize and
SetTextSize) methods.

For the TextEdit object, there is always an active insert index or
selection.  Setting a property on the TextEdit object applies to the
current selection or to the text at the current insert index.

This property is used to specify the particular character definition
when using the SetSelect method to define a paragraph style.

**IMPORTANT**: When a string is set to 72 points, for example, then its
height should be 1 inch.

But where do you measure from? (From the top of a capital letter to the
baseline, or, from the lowest decender to the highest ascender? From the
top of the Tile to the bottom of the tile, and so on?) Starting with
version 6.1.2, there is a new standard for all LayoutWindow commands and
the LayoutWindow API: the value is *igTextSizingMethodMapWindow*. This
size type better approximates the size of text placed in Microsoft
applications. Previously placed text uses the
*igTextSizingMethodTraditional* constant. This means that all new text
placed using the new *igTextSizingMethodMapWindow* default is slightly
larger (than it would have been using *igTextSizingMethodTraditional*).

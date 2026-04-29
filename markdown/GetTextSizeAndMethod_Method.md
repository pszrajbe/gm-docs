# GetTextSizeAndMethod Method

::: {align="left"}
  --
  --
:::

Description

The GetTextSizeAndMethod method gets the size and sizing method of the
text edit object. The sizing method indicates how the size value is
applied to the text. For example: one sizing method might determine size
by measuring the height of a capitalized character, while another sizing
method might include many other factors.

Syntax

[object]{.variable}.[GetTextSizeAndType*(dTextSize,
lTextSizeType)*]{.label}

  --------------- ----------- -------------------------------------------------------------------------
  Parameter       Data Type   Description
  dTextSize       Double\*    Required. This output parameter returns the size of the text in meters.
  lTextSizeType   Long\*      Required. This output parameter returns the type of the text. See
  --------------- ----------- -------------------------------------------------------------------------

Remarks

For the TextEdit object, there is always an active insert index or
selection. Setting a property on the TextEdit object applies to the
current selection or to the text at the current insert index.

This property is used to specify the particular character definition
when using the SetSelect method to define a paragraph style.

IMPORTANT: When a string is set to 72 points, for example, then its
height should be 1 inch. But where do you measure from? (From the top of
a capital letter to the baseline, or, from the lowest decender to the
highest ascender? From the top of the Tile to the bottom of the tile,
and so on?) Starting with version 6.1.2, there is a new standard for all
LayoutWindow commands and the LayoutWindow API: the value is
*igTextSizingMethodMapWindow*. This size type better approximates the
size of text placed in Microsoft applications. Previously placed text
uses the *igTextSizingMethodTraditional* constant. This means that all
new text placed using the new *igTextSizingMethodMapWindow* default is
slightly larger (than it would have been using
*igTextSizingMethodTraditional*).

The available sizing method values are:

- *igTextSizingMethodTraditional* (11) -- 0x0b indicating that text
  sizing is determined by the method used in versions prior to GeoMedia
  6.1.2.
- *igTextSizingMethodMapWindow* (21) -- 0x15 indicating that the text
  sizing used is consistent with what is used in the MapWindow.

There are possible other sizing methods that may be returned of
deprecated legacy types, but they are not exposed and cannot be set in
SetTextSizeAndMethod.

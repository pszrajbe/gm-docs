# PrintArea Method

::: {align="left"}
  --
  --
:::

Description

The PrintArea method prints a specified rectangular area of the document
according to the X, Y coordinates.

Syntax

[object]{.variable}.[PrintArea*(X1, Y1, X2, Y2)*]{.label}

  ----------- ----------- ---------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  X1          double      Required. This parameter defines the X-coordinate of one corner of the rectangular area.
  Y1          double      Required. This parameter defines the Y-coordinate of one corner of the rectangular area.
  X2          double      Required. This parameter defines the X-coordinate of the opposite corner of the rectangular area.
  Y2          double      Required. This parameter defines the Y-coordinate of the opposite corner of the rectangular area.
  ----------- ----------- ---------------------------------------------------------------------------------------------------

Remarks

The X, Y coordinates refer to any of the four corners of the rectangular
area as long as the two corners of the parameter definition are opposite
to each other.

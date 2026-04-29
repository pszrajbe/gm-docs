# ZoomArea Method

::: {align="left"}
  --
  --
:::

Description

The ZoomArea method changes the viewing area in a SheetWindow object
according to the range that is specified as X, Y window coordinates.

Syntax

[object]{.variable}.[ZoomArea*(windowX1, windowY1, windowX2,
windowY2)*]{.label}

  ----------- ----------- ---------------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  windowX1    long        Required. This parameter defines the X-coordinate of the first corner of the window rectangle shape.
  windowY1    long        Required. This parameter defines the Y-coordinate of the first corner of the window rectangle shape.
  windowX2    long        Required. This parameter defines the X-coordinate of the opposite corner of the window rectangle shape.
  windowY2    long        Required. This parameter defines the Y-coordinate of the opposite corner of the window rectangle shape.
  ----------- ----------- ---------------------------------------------------------------------------------------------------------

Remarks

The window origin is the upper left corner of the window.  Window
coordinates are in points that equal 1/72 inch.

# ModelToWindow Method

::: {align="left"}
  --
  --
:::

Description

The ModelToWindow method transforms model coordinates to window
coordinates.

Syntax

[object]{.variable}.[ModelToWindow*(modelX, modelY, windowX,
windowY)*]{.label}

  ----------- ----------- ---------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  modelX      double      Required. This parameter defines the X-coordinate to be transformed into the window X-coordinate.
  modelY      double      Required. This parameter defines the Y-coordinate to be transformed into the window X-coordinate.
  windowX     long        Required. This parameter returns the X-coordinate of the window.
  windowY     long        Required. This parameter returns the Y-coordinate of the window.
  ----------- ----------- ---------------------------------------------------------------------------------------------------

Remarks

Model coordinates are in database units (meters), relative to the model
origin, which is the lower left corner of the backdrop.  Window
coordinates are in points (1/72 inch) and relative to the window origin,
which is the upper left corner of the SheetWindow.

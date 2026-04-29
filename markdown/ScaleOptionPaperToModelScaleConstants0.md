# ScaleOption Property

::: {align="left"}
  --
  --
:::

Description

The ScaleOption property sets or returns one of the
PaperToModelScaleConstants which tells how the drawing scale can be
specified or what the Paper-to-Model scale is.

 

Syntax

[object]{.variable}.[ScaleOption]{.label}

Remarks

If the value is igCustomScale, the Paper-to-Model scale ratio is set
with the SetScale method and can be retrieved with the GetScale
method.  Graphic items are stored using model units and mapped to the
outline of the sheet at display time.  The scale determines this
mapping.  Input points are also converted to model units.

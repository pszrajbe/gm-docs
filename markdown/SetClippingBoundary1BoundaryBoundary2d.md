# SetClippingBoundary Method

::: {align="left"}
  --
  --
:::

Description

The SetClippingBoundary method sets the clipping boundary object to be
used when the igBoundaryFrame is the shape that is selected.  This
method sets a persistant Boundary2d object for the sheet.

Syntax

[object]{.variable}.[SetClippingBoundary*(Boundary)*]{.label}

  ----------- ------------ --------------------------------------------------------------------------
  Parameter   Data Type    Description
  Boundary    Boundary2d   Required. This parameter defines the Boundary2d object that is returned.
  ----------- ------------ --------------------------------------------------------------------------

Remarks

The Boundary2d object must be deleted when no longer needed.

Note:  Calling the GetClippingBounday method after calling the
SetClippingBoundary method may not return an identical boundary object
of the original.  It may return only identical border shapes.

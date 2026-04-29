# GetClippingBoundary Method

::: {align="left"}
  --
  --
:::

Description

The GetClippingBoundary method returns the clipping boundary object to
be used when igBoundaryFrame is the shape selected by adding a
persistent Bounday2d object to the sheet.

Since the SmartFrame2d object uses the boundary only for the frame\'s
shape, there is no fill or style information of the boundary returned.

Syntax

[object]{.variable}.[GetClippingBoundary*(Boundary)*]{.label}

  ----------- ------------ ----------------------------------------------------------------------------
  Parameter   Data Type    Description
  Boundary    Boundary2d   Required. This parameter specifies the Boundary2d object that is returned.
  ----------- ------------ ----------------------------------------------------------------------------

Remarks

The Boundary2d object must be deleted when no longer needed.

Note:  Calling the GetClippingBounday method after calling the
SetClippingBoundary method may not return an identical boundary object
of the original.  It may return only identical border shapes.

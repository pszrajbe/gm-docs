# GetFloodPoint Method

::: {align="left"}
  --
  --
:::

Description

The GetFloodPoint method returns the X, Y coordinates of the boundary
flood point.  This point indicates the interior point of the boundary.

Syntax

[object]{.variable}.[GetFloodPoint*(x, y)*]{.label}

  ----------- ----------- ---------------------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  x           double      Required. This parameter defines the value of the X-coordinate that is returned for the boundary flood point.
  y           double      Required. This parameter defines the value of the Y-coordinate that is returned for the boundary flood point.
  ----------- ----------- ---------------------------------------------------------------------------------------------------------------

Remarks

The flood point is the X, Y coordinate that is passed to the specified
parameters of the AddByObjects method of the Boundaries2d collection
object.  This coordinate is used to select the region that is to be
filled.  When a Boundary2d object is selected, a handle is displayed at
the flood point.  The flood point is always contained within the region
that is defined by the Boundary2d object.

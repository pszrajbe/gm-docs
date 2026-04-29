# SetEndPoint Method

::: {align="left"}
  --
  --
:::

Description

The SetEndPoint method sets the X and Y values of the end point.  The
new end point is specified for 2-dimensional objects by the X and Y
coordinates.  As a result of the SetEndPoint method, the object is
repositioned with respect to the new end point.

Note:  The new end point of the object must be set on the original
circumference of the arc object.

Syntax

[object]{.variable}.[SetEndPoint*(x, y)*]{.label}

  ----------- ----------- ----------------------------------------------------------------------
  Parameter   Data Type   Description
  x           double      Required. This value defines the X-value of the object\'s end point.
  y           double      Required. This value defines the Y-value of the object\'s end point.
  ----------- ----------- ----------------------------------------------------------------------

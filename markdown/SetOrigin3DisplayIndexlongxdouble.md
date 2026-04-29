# SetOrigin Method (HatchPatternStyle)

::: {align="left"}
  --
  --
:::

Description

The SetOrigin method sets the origin point coordinates for a
HatchPatternStyle object.  The SetOrigin method for this pattern object
specifies the origin of the hatch line as referenced by the DisplayIndex
parameter.

Syntax

[object]{.variable}.[SetOrigin*(DisplayIndex, x, y)*]{.label}

  -------------- ----------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter      Data Type   Description
  DisplayIndex   long        Required. This value specifies the index in which the origin is located.
  x              double      Required. This value specifies the X-coordinate of the origin of the specified object from the lower left corner of the container object to the lower left corner of the specified model object.
  y              double      Required. This value specifies the Y-coordinate of the origin of the specified object from the lower left corner of the container object to the lower left corner of the specified model object.
  -------------- ----------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

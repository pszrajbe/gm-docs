# GetOrigin Method (HatchPatternStyle)

::: {align="left"}
  --
  --
:::

Description

The GetOrigin method returns the origin point coordinates for a
HatchPatternStyle object.  The GetOrigin method for this pattern object
returns the origin of the hatch line as referenced by the index.

Syntax

[object]{.variable}.[GetOrigin*(DisplayIndex, x, y)*]{.label}

  -------------- ----------- ---------------------------------------------------------------------------------------------
  Parameter      Data Type   Description
  DisplayIndex   long        Required. This value specifies the index in which the origin is located.
  x              double      Required. This value returns the X-coordinate of the origin of the specified pattern style.
  y              double      Required. This value returns the Y-coordinate of the origin of the specified pattern style.
  -------------- ----------- ---------------------------------------------------------------------------------------------

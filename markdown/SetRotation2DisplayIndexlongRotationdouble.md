# SetRotation Method

::: {align="left"}
  --
  --
:::

Description

The SetRotation method specifies a new angle of rotation for a specified
linear element that is used in a HatchPatternStyle object.  The linear
element is specified by its display index.

Syntax

[object]{.variable}.[SetRotation*(DisplayIndex, Rotation)*]{.label}

  -------------- ----------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter      Data Type   Description
  DisplayIndex   long        Required. This parameter defines the value that contains the display index for the linear element. This value is the sequence number in which the linear element is created.
  Rotation       double      Required. This parameter defines the value of the angle at which the new linear element is placed. The angle is specified as horizontal to the right of zero and rotates counter clockwise to be measured for positive angles. Negative angles values may be specified but these angles are translated as a positive value. The angular units are the active angular readout unit.
  -------------- ----------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

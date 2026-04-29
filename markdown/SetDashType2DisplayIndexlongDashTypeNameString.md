# SetDashType Method

::: {align="left"}
  --
  --
:::

Description

The SetDashType method specifies the new linear style to apply to a
specified linear element that is used in a HatchPatternStyle object.

Syntax

[object]{.variable}.[SetDashType*(DisplayIndex, DashTypeName)*]{.label}

  -------------- ----------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter      Data Type   Description
  DisplayIndex   long        Required. This parameter defines the value that contains the display index for the linear element. This value is the sequence number of the hatch style in which the linear element is created.
  DashTypeName   String      Required. This parameter defines the new line style name such as continuous or dashgap style. The following are valid line style (dashtype) strings for this parameter: Continuous, Dash, Chain, Centered Chain, Double Chain, Dot, Dash Dot, Dash Dash Dot, Dash Dot Dot, and End Gap.
  -------------- ----------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

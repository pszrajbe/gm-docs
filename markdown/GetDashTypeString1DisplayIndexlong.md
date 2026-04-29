# GetDashType Method

::: {align="left"}
  --
  --
:::

Description

The GetDashType method returns a value that contains the dash type style
name that is currently applied to a specified linear element that is
used in a HatchPatternStyle object.  This method returns the name as a
String.

Syntax

[object]{.variable}.[GetDashType*(DisplayIndex)*]{.label}

  -------------- ----------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter      Data Type   Description
  DisplayIndex   long        Required. This parameter defines the value that contains the display index for the linear element. This value is the sequence number in which the linear element was created.
  -------------- ----------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Remarks

The following are valid line style (dashtype) strings for this method:

Continuous

Dash

Chain

Centered Chain

Double Chain

Dot

Dash Dot

Dash Dash Dot

Dash Dot Dot

End Gap

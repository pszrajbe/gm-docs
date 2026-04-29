# GetDashGap Method (GroupStyle, Symbol2d, . . .)

::: {align="left"}
  --
  --
:::

Description

The GetDashGap method returns the dash and gap characteristics of a
style object.  This method returns an array of Doubles that defines
dashes and gaps for the style.

Syntax

[object]{.variable}.[GetDashGap*(DashCount, Dashes)*]{.label}

  ----------- ----------- -------------------------------------------------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  DashCount   long        Required. This parameter defines the count of the dashes and the gaps.
  Dashes      VARIANT     Required. This parameter defines the array of Doubles that contains the length of the dashes and the gaps, including each one separately.
  ----------- ----------- -------------------------------------------------------------------------------------------------------------------------------------------

# GetDashGap Method (HatchPatternStyle)

::: {align="left"}
  --
  --
:::

Description

The GetDashGap method returns the dash name and gap characteristics of
the specified hatch line.  The GetDashGap method returns a String that
defines the hatch type name.

Syntax

[object]{.variable}.[GetDashGap*(DisplayIndex, ArrayCount,
DashGapArray)*]{.label}

  -------------- ----------- --------------------------------------------------------------------------------------------------------------------------------
  Parameter      Data Type   Description
  DisplayIndex   long        Required. This parameter defines the point by which to return the hatch style name.
  ArrayCount     long        Required. This parameter defines the count of the dashes and the gaps.
  DashGapArray   VARIANT     Required. This parameter defines the array that contains the length of the dashes and the gaps, including each one separately.
  -------------- ----------- --------------------------------------------------------------------------------------------------------------------------------

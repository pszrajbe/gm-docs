# SetDashGap Method (HatchPatternStyle)

::: {align="left"}
  --
  --
:::

Description

The SetDashGap method sets the dash name and gap characteristics of the
specified hatch line.  The SetDashGap method sets a String that defines
the hatch type.

Syntax

[object]{.variable}.[SetDashGap*(DisplayIndex, ArrayCount,
DashGapArray)*]{.label}

  -------------- ----------- --------------------------------------------------------------------------------------------------------------------------------
  Parameter      Data Type   Description
  DisplayIndex   long        Required. This parameter defines the point by which to return the hatch style name.
  ArrayCount     long        Required. This parameter defines the count of the dashes and the gaps.
  DashGapArray   VARIANT     Required. This parameter defines the array that contains the length of the dashes and the gaps, including each one separately.
  -------------- ----------- --------------------------------------------------------------------------------------------------------------------------------

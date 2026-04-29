# Item Property (HatchPatternStyles)

::: {align="left"}
  --
  --
:::

Description

The Item property returns the HatchPatternStyle object for this
collection of HatchPatternStyles objects according to the specified
index.

The Item property specifies the position to which the HatchPatternStyle
object exists in the collection.  If the Index parameter is defined as
numeric, the value must be 1 or the value of the Count property of the
HatchPatternStyles object.  If it is defined as a string, the Index
parameter should correspond to the String name when it was added to the
collection.

Syntax

[object]{.variable}.[Item*(Index)*]{.label}

  ----------- ----------- ----------------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Index       VARIANT     Required. This parameter defines the numeric position to which the HatchPatternStyle object is returned.
  ----------- ----------- ----------------------------------------------------------------------------------------------------------

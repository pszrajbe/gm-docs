# Item Property (FillStyles)

::: {align="left"}
  --
  --
:::

Description

The Item property returns the FillStyle object for this collection of
FillStyles objects according to the specified index.

The Item property specifies the position to which the FillStyle object
exists in the collection.  If the Index parameter is defined as numeric,
the value must be 1 or the value of the Count property of the FillStyles
object.  If it is defined as a string, the Index parameter should
correspond to the String name when it was added to the collection.

Syntax

[object]{.variable}.[Item*(Index)*]{.label}

  ----------- ----------- ------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Index       VARIANT     Required. This parameter defines the position to which the FillStyle object is returned.
  ----------- ----------- ------------------------------------------------------------------------------------------

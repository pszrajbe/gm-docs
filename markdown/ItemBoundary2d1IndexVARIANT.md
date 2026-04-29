# Item Property (Boundaries2d)

::: {align="left"}
  --
  --
:::

Description

The Item property returns the Boundary2d object for this collection of
Boundaries2d objects.

The Item property specifies the position to which the Boundary2d object
exists in the collection.  If the Index parameter is defined as numeric,
the value must be 1 or the value of the Count property of the
Boundaries2d object.  If it is defined as a string, the Index parameter
should correspond to the String name when it was added to the
collection.

Syntax

[object]{.variable}.[Item*(Index)*]{.label}

  ----------- ----------- -----------------------------------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Index       VARIANT     Required. This parameter defines the numeric location in the list of Boundary2d objects or the name of a Boundary2d object.
  ----------- ----------- -----------------------------------------------------------------------------------------------------------------------------

# Item Property (Arcs2d)

::: {align="left"}
  --
  --
:::

Description

The Item property returns the Arc2d object for this collection of Arcs2d
objects.

The Item property specifies the position to which the Arc2d object
exists in the collection.  If the Index parameter is defined as numeric,
the value must be 1 or the value of the Count property of the Arcs2d
object.  If it is defined as a string, the Index parameter should
correspond to the String name when it was added to the collection.

Syntax

[object]{.variable}.[Item*(Index)*]{.label}

  ----------- ----------- -------------------------------------------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Index       VARIANT     Required. This parameter specifies the numeric position in the list of Arc2d objects or the name of an Arc2d object to be returned.
  ----------- ----------- -------------------------------------------------------------------------------------------------------------------------------------

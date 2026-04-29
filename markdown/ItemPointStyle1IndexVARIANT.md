# Item Property (PointStyles)

::: {align="left"}
  --
  --
:::

Description

The Item property for the PointStyles object returns a PointStyle object
as specified according to the definition of the Index.

The Item property specifies the position to which the PointStyle object
exists in the collection.  If the Index parameter is defined as numeric,
the value must be 1 or the value of the Count property of the
PointStyles object.  If it is defined as a string, the Index parameter
should correspond to the String name when it was added to the
collection.

Syntax

[object]{.variable}.[Item*(Index)*]{.label}

  ----------- ----------- -------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Index       VARIANT     Required. This parameter defines the position to which the PointStyle object is returned.
  ----------- ----------- -------------------------------------------------------------------------------------------

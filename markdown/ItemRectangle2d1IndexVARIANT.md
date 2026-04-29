# Item Property (Rectangles2d)

::: {align="left"}
  --
  --
:::

Description

The Item property returns the Rectangle2d object for this collection of
Rectangles2d objects according to the specified index.

The Item property specifies the position to which the Rectangle2d object
exists in the collection.  If the Index parameter is defined as numeric,
the value must be 1 or the value of the Count property of the
Rectangles2d object.  If it is defined as a string, the Index parameter
should correspond to the String name when it was added to the
collection.

Syntax

[object]{.variable}.[Item*(Index)*]{.label}

  ----------- ----------- --------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Index       VARIANT     Required. This parameter defines the position to which the Rectangle2d object is returned.
  ----------- ----------- --------------------------------------------------------------------------------------------

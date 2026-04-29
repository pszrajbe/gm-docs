# Item Property (BoundingObjects2d, DrawingObjects, . . .)

::: {align="left"}
  --
  --
:::

Description

For the specified objects, this property returns an object in the
collection according to the definition of the index.

The Item property specifies the position to which the object exists in
the collection.  If the Index parameter is defined as numeric, the value
must be 1 or the value of the Count property of the collection
object.  If it is defined as a string, the Index parameter should
correspond to the String name when it was added to the collection.

Syntax

[object]{.variable}.[Item*(Index)*]{.label}

  ----------- ----------- ----------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Index       VARIANT     Required. This parameter defines the position to which the object is returned from the collection.
  ----------- ----------- ----------------------------------------------------------------------------------------------------

# Remove Method (Groups, SelectSet, . . .)

::: {align="left"}
  --
  --
:::

Description

For the indicated objects, the Remove method removes the object or
objects according to the specified index.

For the Groups object, this method deletes the specified object and
those objects contained therein.

For the LayerGroup object, this method removes a Layer object from the
group.

For the SelectSet object, this method removes the object from the
SelectSet to which is indicated by the index.

For the VariableList object, this method removes a Variable object from
the collection according to the specified index.

Syntax

[object]{.variable}.[Remove*(Index)*]{.label}

  ----------- ----------- -------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Index       VARIANT     Required. This parameter defines the position to which the object is removed.
  ----------- ----------- -------------------------------------------------------------------------------

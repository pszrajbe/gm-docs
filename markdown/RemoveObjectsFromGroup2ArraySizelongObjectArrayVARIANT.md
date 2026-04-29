# RemoveObjectsFromGroup Method

::: {align="left"}
  --
  --
:::

Description

The RemoveObjectsFromGroup method removes the indicated objects from the
group, given the array.

Syntax

[object]{.variable}.[RemoveObjectsFromGroup*(ArraySize,
ObjectArray)*]{.label}

  ------------- ----------- ------------------------------------------------------------------------------------------------
  Parameter     Data Type   Description
  ArraySize     long        Required. This parameter specifies the size of the array of objects to be removed.
  ObjectArray   VARIANT     Required. This parameter specifies the objects in the array to be removed from the collection.
  ------------- ----------- ------------------------------------------------------------------------------------------------

Remarks

This method allows removable of objects from the collection without
using the SelectSet object.

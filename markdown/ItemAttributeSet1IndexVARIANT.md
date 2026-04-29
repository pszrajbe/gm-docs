# Item Property (AttributeSets)

::: {align="left"}
  --
  --
:::

Description

This default property returns the specified AttributeSet object that is
defined by the Index argument.

The Item property specifies the position to which the AttributeSet
object exists in the collection.  If the Index parameter is defined as
numeric, the value must be 1 or the value of the Count property of the
AttributeSets object.  If it is defined as a string, the Index parameter
should correspond to the String name when it was added to the
collection.

Syntax

[object]{.variable}.[Item*(Index)*]{.label}

  ----------- ----------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Index       VARIANT     Required. This parameter defines the specific AttributeSet object to be returned from the collection. This may be an Integer or a String that contains the name of the AttributeSet object.
  ----------- ----------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

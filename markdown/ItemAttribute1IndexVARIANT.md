# Item Property (AttributeSet)

::: {align="left"}
  --
  --
:::

Description

This default property returns the Attribute object that is specified by
the Index.

The Item property specifies the position to which the Attribute object
exists in the collection.  If the Index parameter is defined as numeric,
the value must be 1 or the value of the Count property of the
AttributeSet object.  If it is defined as a string, the Index parameter
should correspond to the String name when it was added to the
collection.

Syntax

[object]{.variable}.[Item*(Index)*]{.label}

  ----------- ----------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Index       VARIANT     Required. This parameter defines the specific Attribute object in the collection to be returned. This may be an Integer or a String that contains the name of the Attribute object.
  ----------- ----------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

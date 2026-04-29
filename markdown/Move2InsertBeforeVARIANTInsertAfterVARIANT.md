# Move Method (Section)

::: {align="left"}
  --
  --
:::

Description

The Move method moves the Section object and repositions it according to
its relative position to another Section object.

The Section to be moved is specified by its Name property.

Syntax

[object]{.variable}.[Move*(InsertBefore, InsertAfter)*]{.label}

  -------------- ----------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter      Data Type   Description
  InsertBefore   VARIANT     Required. This parameter specifies the Section object that is to be preceded by the moved Section object. The String that specifies this Section object is its Name property.
  InsertAfter    VARIANT     Required. This parameter specifies the Section object that is to be followed by the moved Section object. The String that specifies this Section object is its Name property.
  -------------- ----------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Remarks

The parameters InsertBefore and InsertAfter are both displayed as
required arguments.  However, only one or the other must be defined.

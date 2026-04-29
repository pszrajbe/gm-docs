# AddDocumentObjects Method

::: {align="left"}
  --
  --
:::

Description

The AddDocumentObjects method enables graphic objects to be copied from
one Document object to another Document object without using the
clipboard.

Syntax

[object]{.variable}.[AddDocumentObjects*(fromDocument, ArraySize,
ObjectArray, ArrayOutputSize, ObjectOutputArray)*]{.label}

  ------------------- ----------- ------------------------------------------------------------------------------------------------------------
  Parameter           Data Type   Description
  fromDocument        Document    Required. This parameter defines the Document object from which objects are copied.
  ArraySize           long        Required. This parameter defines the size of the array of objects being copied.
  ObjectArray         VARIANT     Required. This parameter defines the array of objects that are copied.
  ArrayOutputSize     long        Required. This parameter returns the size of the array of objects that were copied to the Document object.
  ObjectOutputArray   VARIANT     Required. This parameter returns the array of objects that were copied to the Document object.
  ------------------- ----------- ------------------------------------------------------------------------------------------------------------

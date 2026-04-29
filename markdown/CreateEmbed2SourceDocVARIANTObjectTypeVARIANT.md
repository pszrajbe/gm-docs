# CreateEmbed Method

::: {align="left"}
  --
  --
:::

Description

The CreateEmbed method creates an embedded object in the SmartFrame2d.

Syntax

[object]{.variable}.[CreateEmbed*([\[SourceDoc\]]{.variable}([\[ObjectType\]]{.variable})*]{.label}

  ------------ ----------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter    Data Type   Description
  SourceDoc    VARIANT     Optional. This parameter defines the filename of the document that is used as a template for the embedded object. If not specified, the embedding will be created from a new object. Creating a new object automatically launches the application that is associated with the new type of object.
  ObjectType   VARIANT     Optional. This parameter defines the name of the OLE object type of the embedded object. This parameter is not needed if SourceDoc is specified, but required if SourceDoc is not specified.
  ------------ ----------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Remarks

When you create a new object, the application associated with the
ObjectType must be correctly registered in the registry.  This is
generally done when the application is installed.

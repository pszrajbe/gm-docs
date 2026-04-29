# CreateLink Method

::: {align="left"}
  --
  --
:::

Description

The CreateLink method creates a linked object from the contents of a
file.

Syntax

[object]{.variable}.[CreateLink*([\[SourceDoc\]]{.variable}([\[SourceItem\]]{.variable})*]{.label}

  ------------ ----------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter    Data Type   Description
  SourceDoc    VARIANT     Optional. This parameter defines the filename of the document that is used as a template for the embedded object. If not specified, the embedding will be created from a new object. Creating a new object automatically launches the application that is associated with the new type of object.
  SourceItem   VARIANT     Optional. This parameter defines the name of the linked object. This parameter is not needed if SourceDoc is specified, but required if SourceDoc is not specified.
  ------------ ----------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Add Method (Symbols)

::: {align="left"}
  --
  --
:::

Description

The Add method creates a new Symbol2d object and adds it to the Symbols
collection object, according to the specific parameter input.

Syntax

[object]{.variable}.[Add*(insertionType, filePath, x,
y([\[z\]]{.variable}([\[HandlesSymbolLayers\]]{.variable}([\[DefinitionName\]]{.variable}([\[UseDateTime\]]{.variable})*]{.label}

  --------------------- ----------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter             Data Type   Description
  insertionType         long        Required. This parameter defines the type of insertion that can be used to create the symbol with the specified file. To define this parameter, choose from the following values:
  filePath              String      Required. This parameter defines the name of the full or local path of the initial source document.
  x                     double      Required. This parameter defines the X-coordinate of the origin of the symbol.
  y                     double      Required. This parameter defines the Y-coordinate of the origin of the symbol.
  z                     VARIANT     Optional. This parameter defines the Z-coordinate of the origin of the symbol.
  HandlesSymbolLayers   VARIANT     Optional. This parameter returns whether document layer settings will control symbol graphics.
  DefinitionName        VARIANT     Optional. This parameter specifies the name associated with the symbol definition. Note: This applies only to shared embedded symbols with relative path assignments.
  UseDateTime           VARIANT     Optional. This parameter specifies the source document\'s time stamp.
  --------------------- ----------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

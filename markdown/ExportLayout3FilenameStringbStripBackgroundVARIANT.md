# ExportLayout Method

::: {align="left"}
  --
  --
:::

Description

The ExportLayout method performs an export, saving data to a file to be
used as a Layout template.

This method saves only the 2D graphics and smartframes of the active
layout sheet in the Layout Window and creates an external (.glt) file
that can be used as a template.

Syntax

[object]{.variable}.[ExportLayout*(Filename([\[bStripBackground\]]{.variable}([\[bStripMoniker\]]{.variable})*]{.label}

  ------------------ ----------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter          Data Type   Description
  Filename           String      Required. This parameter must be defined and contain one of the supported file types.
  bStripBackground   VARIANT     Optional. This parameter defaults to False and determines whether the associated background sheet is also exported.
  bStripMoniker      VARIANT     Optional. This parameter defaults to False and determines whether the graphics in the smartframes are also exported. If False, graphics are exported. If True, monikers are removed - exporting empty smartframes.
  ------------------ ----------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

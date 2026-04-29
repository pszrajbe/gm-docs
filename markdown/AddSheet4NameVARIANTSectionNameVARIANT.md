# Add Method (Sheets)

::: {align="left"}
  --
  --
:::

Description

The Add method creates a new Sheet object and adds it to the Sheets
collection object.

Syntax

[object]{.variable}.[Add*(Name([\[SectionName\]]{.variable}([\[InsertBefore\]]{.variable}([\[InsertAfter\]]{.variable})*]{.label}

  -------------- ----------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter      Data Type   Description
  Name           VARIANT     Required. This parameter defines the name of the new Sheet object.
  SectionName    VARIANT     Optional. This parameter defines the section in which to place the sheet.
  InsertBefore   VARIANT     Optional. This parameter defines the value that specifies the sheet before which the new sheet is added. The new sheet belongs to the same section as the sheet that is specified by InsertAfter.
  InsertAfter    VARIANT     Optional. This parameter defines the value that specifies the sheet after which the new sheet is added. The new sheet belongs to the same section as the sheet that is specified by InsertBefore.
  -------------- ----------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Remarks

One of the named arguments (SectionName, InsertBefore, InsertAfter) may
be specified at one time.  If none are specified, the new sheet is added
to the end of the active section in the active window.  If no section is
active, the first section will be used.

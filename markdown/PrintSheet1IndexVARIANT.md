# PrintSheet Method

::: {align="left"}
  --
  --
:::

Description

The PrintSheet method prints a single sheet of the document according to
the specified Index.

Syntax

[object]{.variable}.[PrintSheet*(Index)*]{.label}

  ----------- ----------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Index       VARIANT     Required. This parameter defines the sheet that is to be printed. If this is a String, it exists as the name of the sheet. If this is numeric, the value is the index in the Sheets collection of the active section.
  ----------- ----------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Remarks

If the Index is the name of a sheet, it can be any sheet in any section
of the document.

If the Index is numeric, the value must be in the active section
only.  The ActiveSection property defines the active Section
object.  The Sheets property of the Section object defines its
collection of Sheet object.

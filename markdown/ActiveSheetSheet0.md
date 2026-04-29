# ActiveSheet Property

::: {align="left"}
  --
  --
:::

Description

The ActiveSheet property returns the active Sheet object.  When used
with a SheetWindow and Document object, this is the top sheet in the
view and the one which contains any placed graphic objects.  When used
with a Document object, this property returns the active Sheet in the
active window.

Syntax

[object]{.variable}.[ActiveSheet]{.label}

Remarks

The active sheet is the sheet that displays on top in a window or view
and receives any newly placed graphic items.  Setting the active sheet
in one window does not make that sheet active in all windows.  When used
with the Document object and no window is active, this property returns
the first section in the document.

# Characters Property

::: {align="left"}
  --
  --
:::

Description

The Characters property sets or returns the character data.  The
Characters property is a read-write String.

Syntax

[object]{.variable}.[Characters]{.label}

Remarks

For the TextEdit object, there is always an active insert index or
selection.  Setting a property on the TextEdit object applies to the
current selection or to the text at the current insert index.

Before defining the Characters property, call the SetSelect method to
define the specific text to be returned.

This property is used to specify the particular character definition
when using the SetSelect method to define a paragraph style.

# GetSelect Method

::: {align="left"}
  --
  --
:::

Description

The GetSelect method returns the beginning and the ending range of the
current selection.

Syntax

[object]{.variable}.[GetSelect*(Start, End)*]{.label}

  ----------- ----------- --------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Start       long        Required. This parameter defines the beginning of the range for the selection.
  End         long        Required. This parameter defines the ending of the range for the selection.
  ----------- ----------- --------------------------------------------------------------------------------

Remarks

If no selection is made, the current insert index is returned as the
Start and End parameter values.

This property is used to specify the particular character definition
when using the SetSelect method to define a paragraph style.

# Import Method

::: {align="left"}
  --
  --
:::

Description

This method imports the style from a resource file to the local document
by returning the LinearStyle object.

Syntax

[object]{.variable}.[Import*(Name)*]{.label}

  ----------- ----------- ----------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Name        String      Required. This parameter defines the String name of the LinearStyle object that is returned.
  ----------- ----------- ----------------------------------------------------------------------------------------------

Remarks

To turn off any applied overrides on placed symbols, use the linear
style \"As Drawn\" and set it for the symbol. This style allows the
placed symbol to appear as it would in the symbol source document.

Following example illustrates using this method:

Dim objLinearStyle As RAD2d.LinearStyle\
\
Set objLinearStyle = objDoc.LinearStyles.Import(\"As Drawn\")\
\
Set objSym.LinearStyle = objLinearStyle

# LinearStyle Property

::: {align="left"}
  --
  --
:::

Description

The LinearStyle property returns the style object for the specified
object by returning the LinearStyle object.

Syntax

[object]{.variable}.[LinearStyle]{.label}

Remarks

With placed symbols -

To turn off any applied overrides on placed symbols, use the linear
style \"As Drawn\" and set it for the symbol. This style allows the
placed symbol to appear as it would in the symbol source document.

Following example illustrates using this linear style:

Dim objLinearStyle As RAD2d.LinearStyle\
\
Set objLinearStyle = objDoc.LinearStyles.Import(\"As Drawn\")\
\
Set objSym.LinearStyle = objLinearStyle

# GetPreview Method

::: {align="left"}
  --
  --
:::

Description

This method generates a picture that represents the specified style
object by returning the StdPicture object.

This method can be used only within the application space, such as
loaded as a macro.

Note:   To reference the StdPicture object properties, select
Project\>References from the Visual Basic menu.  Select the Standard OLE
Types library.  This file also may be referenced by selecting the
olepro32.dll library.

Syntax

[object]{.variable}.[GetPreview*(Width, Height)*]{.label}

  ----------- ----------- ----------------------------------------------------------------------------
  Parameter   Data Type   Description
  Width       long        Required. This parameter defines the width in which to display the image.
  Height      long        Required. This parameter defines the height in which to display the image.
  ----------- ----------- ----------------------------------------------------------------------------

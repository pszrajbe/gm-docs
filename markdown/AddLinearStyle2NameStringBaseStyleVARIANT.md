# Add Method (LinearStyles)

::: {align="left"}
  --
  --
:::

Description

The Add method creates a LinearStyle object by returning this
object.  This method names the new linear style but the linear style
characteristics must be set through the methods and properties of the
LinearStyle object.  For example, after creating the new linear style,
set the Color property to define the color of the linear style.

Optionally, the new linear style can be based on an existing linear
style.  To base the new style on an existing linear style, specify the
name of the linear style to copy, in the Parent argument.  Variations of
the copied style are made through the methods and properties of the
LinearStyle object.

Syntax

[object]{.variable}.[Add*(Name([\[BaseStyle\]]{.variable})*]{.label}

  ----------- ----------- ------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Name        String      Required. This parameter defines the name of the new linear style.
  BaseStyle   VARIANT     Optional. This parameter defines the name of the style object on which the new style is based.
  ----------- ----------- ------------------------------------------------------------------------------------------------

Remarks

If changes occur to the linear style on which the new linear style is
based, the changes are reflected in the new linear style.  These changes
occur only to those characteristics that have not been modified from the
original.

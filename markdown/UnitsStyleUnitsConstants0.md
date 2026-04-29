# Units Property

::: {align="left"}
  --
  --
:::

Description

The Units property sets or returns the units in which the linear width
is defined or interpreted.  The Units property is a read-write
Long.  Values in which to define this property are available in the
StyleUnitsConstants.

 

Syntax

[object]{.variable}.[Units]{.label}

Remarks

For some objects before changing or overriding the current setting of
the Units property, the Width property must be changed or
overridden.  If the Width property is not modified first, the Units
property may not return the expected value.

Note:  For TextBox, TextCharStyle, and TextStyle objects, only two
definitions are supported for text:  igDesignStyleUnits (World) and
igPaperStyleUnits (Paper).  The TextBox object determines the units for
the text that is displayed.

When a TextBox object is created, the units are set according to the
definition of the active style as defined by the Active property of the
TextStyles object.  If this setting is igPaperStyleUnits, then the new
TextBox object is defined with igPaperStyleUnits.  This is also true if
the active style is igDesignStyleUnits.

Note:  If a new TextStyle object is created and assigned to the TextBox
object, it is automatically converted to the units definition of the
TextBox object.

# FormatUnit Method

::: {align="left"}
  --
  --
:::

Description

The FormatUnit method accepts a value in database units as input and
returns a String value in the user-specified unit and precision.

Syntax

[object]{.variable}.[FormatUnit*(UnitType, DataBaseUnits)*]{.label}

  --------------- ------------------- -----------------------------------------------------------------------------------------------------
  Parameter       Data Type           Description
  UnitType        UnitTypeConstants   Required. This parameter defines the type of measurement.
  DataBaseUnits   double              Required. This parameter defines the value in database units that is converted into a String value.
  --------------- ------------------- -----------------------------------------------------------------------------------------------------

Remarks

Defining Model Space Units (Meters) returns the String and displays it
as the unit that is user-defined.

# ParseUnit Method

::: {align="left"}
  --
  --
:::

Description

The ParseUnit method accepts a valid unit String as input and returns
the corresponding value in database units.  This method returns a Double
value.

Syntax

[object]{.variable}.[ParseUnit*(UnitType, InputUnits)*]{.label}

  ------------ ------------------- ----------------------------------------------------------------------------------------------------------
  Parameter    Data Type           Description
  UnitType     UnitTypeConstants   Required. This parameter defines the type of measurement.
  InputUnits   String              Required. This parameter defines the value of the parsed measurement that is returned as database units.
  ------------ ------------------- ----------------------------------------------------------------------------------------------------------

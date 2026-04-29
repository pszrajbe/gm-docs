# Add Method (SmartFrame2dStyles)

::: {align="left"}
  --
  --
:::

Description

The Add method creates a new SmartFrame2dStyle object from a copy of an
existing SmartFrame2dStyle object.  The new object is added to the
SmartFrame2dStyles collection object.

Syntax

[object]{.variable}.[Add*(Name, Parent)*]{.label}

  ----------- ----------- -------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Name        String      Required. This parameter defines the name of the new SmartFrame2dStyle object
  Parent      String      Required. This parameter defines the name of the SmartFrame2dStyle object that is to be copied.
  ----------- ----------- -------------------------------------------------------------------------------------------------

Remarks

The SmartFrame2dStyle object that is created inherits the
characteristics of the SmartFrame2dStyle object on which it is
based.  After it is placed, the new SmartFrame2dStyle object can be
customized through its methods and properties.

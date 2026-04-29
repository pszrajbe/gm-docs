# DisplayPropertiesDialog Method

::: {align="left"}
  --
  --
:::

Description

The DisplayPropertiesDialog method displays the Properties dialog of the
Printer object.

Note:  Any changes that are made to the printer settings will be
reflected in the properties of the Printer object.

Syntax

[object]{.variable}.[DisplayPropertiesDialog*(HWnd, Result)*]{.label}

  ----------- ----------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  HWnd        long        Required. This parameter identifies the window that actually owns the Properties dialog. This can be any valid window handle, or it can be NULL if the dialog box has no owner.
  Result      long        Required. This parameter defines the value of the button that was clicked when exiting the dialog window. Valid values are: 1 - OK button, 2 - Cancel button
  ----------- ----------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

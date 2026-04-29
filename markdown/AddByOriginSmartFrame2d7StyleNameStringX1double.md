# AddByOrigin Method

::: {align="left"}
  --
  --
:::

Description

The AddByOrigin method adds a SmartFrame2d object by specifying the
origin and frame cropping distances.

Syntax

[object]{.variable}.[AddByOrigin*(StyleName, X1, Y1, Top, bottom, Left,
right)*]{.label}

  ----------- ----------- ------------------------------------------------------------------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  StyleName   String      Required. This parameter defines the name of the style that is used to get default state data for the SmartFrame2d object.
  X1          double      Required. This parameter defines X-value of the origin position of the contained object specified in the world coordinate system container.
  Y1          double      Required. This parameter defines Y-value of the origin position of the contained object that is specified in the world coordinate system of the container.
  Top         double      Required. This parameter defines the top of the frame cropping.
  bottom      double      Required. This parameter defines the bottom of the frame cropping.
  Left        double      Required. This parameter defines the left of the frame cropping.
  right       double      Required. This parameter defines the right of the frame cropping.
  ----------- ----------- ------------------------------------------------------------------------------------------------------------------------------------------------------------

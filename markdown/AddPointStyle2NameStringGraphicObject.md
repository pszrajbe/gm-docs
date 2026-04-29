# Add Method (PointStyles)

::: {align="left"}
  --
  --
:::

Description

This method adds a new PointStyle object to the PointStyles collection
by returning a PointStyle object.

Note:  The parameter Graphic must be specified as a graphic object, a
PointStyle object, or the name of an existing PointStyle object.  If a
PointStyle object is defined, it becomes the base style of the new
object.

Syntax

[object]{.variable}.[Add*(Name, Graphic)*]{.label}

  ----------- ----------- ---------------------------------------------------------------------------------------------------------------------------------------------
  Parameter   Data Type   Description
  Name        String      Required. This parameter defines the String name of the PointStyle object.
  Graphic     Object      Required. This parameter defines the graphic or PointStyle object. Specifying a PointStyle object creates the base style of the new object.
  ----------- ----------- ---------------------------------------------------------------------------------------------------------------------------------------------

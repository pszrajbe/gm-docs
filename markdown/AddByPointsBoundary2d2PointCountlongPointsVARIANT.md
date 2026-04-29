# AddByPoints Method

::: {align="left"}
  --
  --
:::

Description

The AddByPoints method creates a Boundary2d object that is defined by a
list of coordinates.

Syntax

[object]{.variable}.[AddByPoints*(PointCount, Points)*]{.label}

  ------------ ----------- -----------------------------------------------------------------------------------------------------------------------
  Parameter    Data Type   Description
  PointCount   long        Required. This parameter defines the number of coordinates that are in the points array.
  Points       VARIANT     Required. This parameter defines the X and Y coordinates of the points that are used to define the boundary geometry.
  ------------ ----------- -----------------------------------------------------------------------------------------------------------------------

Remarks

The active fill style is assigned to the Boundary2d object that is
created by this method.  No relationships to bounding objects are
created by this method.  This method can create only a simple boundary
without any holes.

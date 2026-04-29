# StaticGridSpacing Property

::: {align="left"}
  --
  --
:::

Description

The StaticGridSpacing property sets or returns the spacing for the
static grid.

The StaticGridSpacing property is a read-write Double.  This value
defines the unit measurement in meters.  For this property, the grid
type must be set to igGridStatic.  To display the spacing, the grid
display must be set to True.

Note:  To convert the spacing of the static grid from meters to feet,
set the ParseUnit method of the Document object before setting the
StaticGridSpacing property.

Syntax

[object]{.variable}.[StaticGridSpacing]{.label}

Remarks

For this property, the grid type must be set to igGridStatic.  To
display the spacing, the grid display must be set to True.

Note:  To convert the spacing of the static grid from meters to feet,
set the ParseUnit method of the Document object before setting the
StaticGridSpacing property.

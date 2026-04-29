# Spacing Property

::: {align="left"}
  --
  --
:::

Description

The Spacing property sets or returns the distance between the primary
hatch lines in a hatch pattern.  This distance is interpreted according
to the current system active unit of measure that is set by the Units
property.  The Spacing property is only applicable when the fill type
(controlled by the PatternType) is set to use a hatch pattern.  The
Spacing property is a read-write Double.

The meaning of this property depends on the fill type.  Get Property
Value returns the spacing of the first set of hatch lines.  Set Property
Value overrides the spacing of the first set of hatch lines.  Spacings
for all hatch lines are scaled by the same scale factor as the first
set.  Legal values for the spacing include only positive
numbers.  Spacing must be set as a non-negative and non-zero.

Syntax

[object]{.variable}.[Spacing]{.label}

Remarks

For the FillStyle object, before setting the Spacing property, the
PatternName property must be defined.

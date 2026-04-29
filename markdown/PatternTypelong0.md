# PatternType Property

::: {align="left"}
  --
  --
:::

Description

The PatternType property returns the type of pattern for the fill style
of the area.  The PatternType property is a read-only Long with the
following values:

  0 = Solid Fill  The solid fill pattern type fills a region with a
solid color only.

  1 = Multiple Patterns  The multiple fills pattern type fills the
region with a combination of the solid, hatch, and symbol patterns.

  2 = Hatch Pattern  The hatch fill pattern type fills the region with a
hatch pattern.

  3 = Symbol Pattern  The symbol fill pattern type fills the region with
a repetitive pattern.

Syntax

[object]{.variable}.[PatternType]{.label}

Remarks

Depending on the setting of this property, other properties are enabled
or disabled.  For example, the FillBackground property is enabled when
the PatternType property returns the values 1, 2, or 3.  The
FillBackground property is disabled when PatternType returns a value of
0.

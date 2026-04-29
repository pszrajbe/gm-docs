# SequenceType Property

### Description

The **SequenceType** property specifies a predefined set of linear
dash-gap sequences along the line to be used in rendering linear
geometry. The Behavior Type is Constant or Dynamic, the Node Location is
Leaf node, the Animation is Standard, and the default value is
*gmgroSequenceTypeSolid.*

### DataType

Long

### Remarks

The Long type specifies the predefined dash styles and an additional
value of custom. The predefined dash styles are as follows:

- *gmgroSequenceTypeSolid* = 0
- *gmgroSequenceTypeDotted* = 1
- *gmgroSequenceTypeMediumDashed* = 2
- *gmgroSequenceTypeLongDashed* = 3
- *gmgroSequenceTypeMediumDashDot* = 4
- *gmgroSequenceTypeShortDashed* = 5
- *gmgroSequenceTypeMediumDashDoubleDot* = 6
- *gmgroSequenceTypeLongDashShortDash* = 7
- *gmgroSequenceTypeLongDashSingleDot* = 8
- *gmgroSequenceTypeLongDashDoubleDot* = 9
- *gmgroSequenceTypeLongDashTripleDot* = 10
- *gmgroSequenceTypeMediumDashShortDash* = 11
- *gmgroSequenceTypeLongDashMediumDash* = 12
- *gmgroSequenceTypeLongDashDoubleMediumDash* = 13
- *gmgroSequenceTypeCustom* = 32767

The *gmgroSequenceTypeCustom* type indicates that the dash-gap sequence
is derived from the **CustomSequence** property.

For 3D styles, this property will be mapped to the best applicable
setting that is supported by the 3D map window. Refer to the table
below.

#### Line Style Mapping

The styles listed in the mapping table reference the applicable Skyline
style values available within TerraExplorer.

  ------------------------------ ----------------------
  **2D Map Window**              **3D Map Window**
  Solid                          LS_SOLID
  Dotted                         LS_DOTS
  Short Dash                     LS_SMALL_DASH
  Medium Dash                    LS_MEDIUM_DASH
  Long Dash                      LS_LARGE_DASH
  Medium Dash Dot                LS_DASH_DOT_DASH
  Medium Dash Double Dot         LS_DASH_DOT_DOT_DASH
  Long Dash Dot                  LS_DASH_DOT_DASH
  Long Dash Double Dot           LS_DASH_DOT_DOT_DASH
  Long Dash Triple Dot           LS_DASH_DOT_DOT_DASH
  Medium Dash Short Dash         LS_DASH_DOT_DASH
  Long Dash Short Dash           LS_DASH_DOT_DASH
  Long Dash Medium Dash          LS_DASH_DOT_DASH
  Long Dash Double Medium Dash   LS_DASH_DOT_DOT_DASH
  Custom                         LS_SOLID
  ------------------------------ ----------------------

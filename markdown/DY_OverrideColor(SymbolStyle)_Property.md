# OverrideColor (SymbolStyle) Property

### Description

The **OverrideColor (SymbolStyle)** property specifies the override
color of the pre-defined symbols and the override color of the
file-based symbols. The Behavior Type is Constant or Dynamic, the Node
Location is Leaf node, the Animation is Standard and Ramped, and the
default value is NULL.

### DataType

Long (COLORREF)

### Remarks

This property tells the file-based symbol to override the graphic style
component colors with this color. If the color is not supplied or if the
value is NULL, the color is ignored. If a color is not supplied for the
pre-defined symbols, the color of black is assumed.

This property is supported when used for either 2D or 3D styles.

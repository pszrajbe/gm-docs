# Translucency (SymbolStyle) Property

### Description

The **Translucency (SymbolStyle)** property specifies the translucency
value to be applied to both the predefined and the file-based styles. In
both cases, this property is independent of the override color which is
not required for either symbol type. If the override color is not
supplied, the translucency is applied to each color in the symbol. The
Behavior Type is Constant or Dynamic, the Node Location is Leaf node,
the Animation is Standard and Ramped, and the default value is 0
(opaque).

### DataType

Long

### Remarks

The range of values for this property is between 0 and 100.

For 3D styles, this property is not supported and will be ignored.

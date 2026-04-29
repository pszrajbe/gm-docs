# InteriorBoundaryTint Property

### Description

The **InteriorBoundaryTint** property specifies how the brush that
paints the boundary will be aligned against the boundary geometry. If
the geometry is a boundary, the brush can be aligned to the inside of
the boundary. The Behavior Type is Constant or Dynamic, the Node
Location is Leaf node, the Animation is Standard, and the default value
is False (0).

### DataType

Boolean

### Remarks

This property is only used in the context of a boundary feature. It is
ignored in the context of a linear feature where it is not applicable.

For 3D styles, this property is not supported and will be ignored.

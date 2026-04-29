# Replacewith3DObject (SymbolStyle) Property

### Description

The **Replacewith3DObject (SymbolStyle)** property sets or gets whether
a 3D object should be placed for a given feature style definition. The
Behavior Type is Constant or Dynamic, the Node Location is Leaf node,
the Animation is None, and the default value is False.

### DataType

Boolean

### Remarks

When True, features using the style definition are placed in a 3D map
window, using a 3D object. The 3D object to be placed is specified by
the **3DObject** property.

This property will be ignored if the **3DObject** property is
unpopulated. For 2D styles, this property is not supported and will be
ignored.
